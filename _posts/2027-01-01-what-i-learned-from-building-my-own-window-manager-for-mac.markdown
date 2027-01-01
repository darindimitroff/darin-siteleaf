---
title: What I learned from building my own window manager for Mac
date: 2027-01-01 12:00:00 +02:00
tags:
- sunlight
- macos
- engineering
excerpt: Sunlight is a window manager for macOS that replaces the desktop with one endless, zoomable canvas. macOS has no API for any of this, so the project became a long series of questions put to the operating system, each answered by a small experiment. This is the story in the order it happened.
---

<style>
.wm-note{border-left:3px solid #ff4f00;background:rgba(128,134,160,.12);padding:.75rem 1rem;border-radius:.2rem;margin-bottom:1.5rem;font-size:.9rem}
.cms .wm-note p{margin:0}
.wm-fig{--wm-ink:#2c334e;--wm-quiet:#5a6180;--wm-edge:#9aa0b8;--wm-accent:#ff4f00;--wm-tint:rgba(128,134,160,.12);margin:1.75rem 0 1.75rem 50%;transform:translateX(-50%);width:min(46rem,calc(100vw - 2rem))}
.night .wm-fig{--wm-ink:#fefefe;--wm-quiet:#b9bfd6;--wm-edge:#6c7596;--wm-tint:rgba(233,235,241,.08)}
.wm-fig figcaption{font-weight:700;font-size:.9rem;margin-bottom:.75rem}
.wm-fig-scroll{overflow-x:auto}
.wm-fig svg{display:block;width:100%;min-width:38rem;height:auto}
.cms table{width:100%;font-size:.85rem;margin-bottom:1.5rem}
.cms th,.cms td{text-align:left;vertical-align:top;padding:.45rem .75rem .45rem 0;border-bottom:1px solid rgba(128,134,160,.35)}
.cms th{font-weight:700}
.cms pre{white-space:pre-wrap;font-size:.72rem;line-height:1.6;padding:.75rem 1rem}
.cms div.highlight,.cms pre.highlight{color:#d5dee0 !important}
.cms h2{margin-top:2.25rem}
</style>

<div class="wm-note">
<p><strong>A note before you read.</strong> This post was written by talking to my AI agent, not directly by me. The agent wrote the text and drew the diagrams, working from Sunlight's code and history and from my direction and feedback.</p>
</div>

[Sunlight](https://sunlight.software) is a window manager for macOS that replaces the desktop with one endless, zoomable canvas. Every open window lives somewhere on it. Pinch out and you see all of them at once, live, video still playing. Fly into one and it is the real window at 1:1, pixel for pixel.

I am a product designer by trade. Sunlight is [open source](https://github.com/spacefarm-digital/sunlight) and in beta. Today it is about 44,000 lines of Swift with 674 tests, plus about 2,000 lines of C that run inside the Dock.

macOS has no API for any of this. So the project became a long series of questions put to the operating system, each answered by a small experiment. This post tells the story in the order it happened: the first prototype, the move into the Dock, the launch, and the method I ended up with.

## 1. It started with one question

Could every window on a Mac live on one canvas, and could you still use them like normal windows?

The first prototype only tried to answer the first half. It was a single borderless window covering the whole screen. Behind it, ScreenCaptureKit streamed each real window as a texture, and the canvas drew those textures as tiles you could pan and zoom. It used public APIs only and ran on a stock Mac.

It looked right. But a picture of a window is not a window. You cannot type into a texture.

The obvious fix is to forward clicks and keys from the picture to the real window. I went the other way, and that decision shaped everything after it. Sunlight never forwards input. It swaps. When you enter a window, the camera flies until the picture is exactly the window’s real size. While that happens, the real window is moved, still hidden behind the canvas, to the exact spot where its picture will land. Then its app is activated, and the real window rises in front of the canvas, matched pixel for pixel. You are now simply using your Mac. I call this the handoff, and the instant of the swap the seam.

One choice made the maths easy. World coordinates on the canvas are screen coordinates when the camera is at rest. At launch the canvas is your desktop at 1:1, and a window’s place on the canvas is a place it could really be.

## 2. The first probe: how does Mission Control do it?

The prototype proved the interaction, but it was heavy. Capturing video of every window costs energy, so only the eight largest windows streamed live, at 30 fps. Everything else was a still picture, refreshed once a second.

Meanwhile Mission Control shows every window, live and scaled, at the display’s full refresh rate. So the next question was simply: how?

The answer is that the window server can draw any window’s surface under a transform. Nothing is captured. The real surface is just composited smaller. But macOS has no window manager role that a third-party app can take. The window server accepts a transform only from the app that owns the window, or from the Dock, which is where Mission Control lives.

So to scale real windows, some code has to run inside the Dock. That is a known technique. [yabai](https://github.com/koekeishiya/yabai)’s scripting addition has done it for years, at the price of turning System Integrity Protection partly off.

Before building anything on top of it, I measured. A standalone test sent 300 transforms through a socket into the Dock and read each one back from the window server. Every transform matched what was asked for. The average round trip was 5.8 ms and the slowest 10 ms. Disconnecting put the window back exactly as it had been. That was enough to commit.

I then rewrote the add-on as Sunlight’s own code. It kept yabai’s socket and message envelope, with credit. It dropped the parts that break with each macOS release, such as searching through the Dock’s own code for its internal objects. What remained was small enough to reason about: a listener and one protocol.

<figure class="wm-fig">
<figcaption>Sunlight never draws your windows: the window server scales the real ones</figcaption>
<div class="wm-fig-scroll">{% include posts/window-manager/architecture.svg %}</div>
</figure>

The only unusual part is the small box inside the Dock. Everything else is an ordinary Mac app talking to the system through the front door.

## 3. A protocol with the Dock

With code in the Dock, the design question became what the two sides should say to each other. I settled on three ideas.

**A lease.** Sunlight asks for a set of windows. The add-on records each window’s transform, its level and the window beneath it, so that ending the lease puts everything back exactly. If Sunlight crashes or quits, the socket closes and every window returns to normal by itself.

**A frame.** While the camera moves, Sunlight sends one small message per screen refresh: a window id and six numbers, an affine transform, for each window. The window’s real frame never changes during a pan or zoom. Only how its surface is drawn changes, so no app is ever told that anything moved. Most frames go to the window server as one transaction, which means every window moves in the same screen update.

**A handoff.** Entering a window is one message. In a single transaction the add-on commits the window’s real position, clears its transform, raises it in front of the canvas and puts every other window back. I ordered the steps so that every state in between looks like either the state before or the state after.

<figure class="wm-fig">
<figcaption>Entering a window swaps the scaled window for the real one in a single step</figcaption>
<div class="wm-fig-scroll">{% include posts/window-manager/handoff.svg %}</div>
</figure>

The window you end up typing in is never a picture. From the seam onward it is the app’s own window, in its real place, and Sunlight is just another app behind it.

The seam took the most care, because it only works if nobody can see it. To check it I recorded the screen at 58 fps and computed the brightness of every frame. A window missing for a single frame shows up as one dark sample in the graph, and it can be matched to a line in the log within 15 ms. The handoff was tuned against that graph until it was flat.

One more detail shows the kind of thinking this layer needs. A new window is born at the front of its window level, so on a zoomed-out canvas it would appear at full size, on top of everything, for a frame or two. The fix was to lift the whole canvas one level up. A new window is then born behind the canvas’s backdrop, and the first time anyone sees it, it is already scaled and in place.

## 4. From an app to the environment

Once the windows on the canvas were real and live, Sunlight stopped feeling like an app you switch to. It wanted to be the desktop itself.

You cannot replace the window server on a Mac. It is protected, and all input goes through it. So I took the other route: keep macOS exactly as it is, and fold everything that happens outside the canvas back into the handoff model.

In practice that meant taking over the Mac’s own ways of getting around, one by one:

- **⌘Tab** is claimed with an event tap. Instead of swapping windows in place, it flies the camera across the canvas to the next app’s window and hands off when it arrives.
- **The Mission Control key** zooms out to show everything.
- **The Dock, Spotlight, notifications and links** still activate apps as they always have. Sunlight notices the activation, works out which window came forward, and moves the camera under it, so that returning to the canvas lands exactly on that window.
- **Spaces** collapse into one Desktop per display, because the canvas already is the bigger space.

The camera flight deserved its own attention, because it is the thing you see hundreds of times a day. It follows the smooth zoom-and-pan path from van Wijk and Nuij’s 2003 paper, which pulls back a little on long trips so you keep your bearings, and it settles with a slight spring. I tuned the spring by feel, and added a line to the log that times every phase of a switch, so that “feels faster” could be checked against numbers.

## 5. Shipping it to other people’s Macs

By now the good version needed System Integrity Protection partly off. That is a lot to ask of someone who has not even seen the product yet.

So I kept the first prototype’s renderer and turned it into the front door. A fresh install starts in demo mode, which needs only the two ordinary permissions. You can try the whole idea in a minute. A setup guide then leads to the full version for those who want it.

|  | Demo mode | Full version |
| --- | --- | --- |
| How a window is drawn | A video stream of it, from ScreenCaptureKit | Its real surface, scaled by the window server |
| What stays live | The 8 largest windows at 30 fps, the rest once a second | Every window, at the display’s refresh rate |
| What it needs | Accessibility and Screen Recording | Accessibility, and SIP partly off |
| Energy while panning | About 20% more | Baseline |

Both renderers sit behind the same canvas, so the app can move between them while running. That turned out to matter a lot, because code inside the Dock depends entirely on the Dock. When the Dock restarts, the add-on is gone. The canvas drops to still pictures, reloads the add-on and carries on. If the Dock goes down three times within a minute of a load, Sunlight stops loading and says so.

The same care went into the install. Exactly one small helper runs as root. The add-on is built into that helper’s binary, so a single hash covers everything that is ever loaded into the Dock. Every private system call is looked up at runtime, and behind each one is either a public path or a feature that turns itself off and says so in the log.

I released Sunlight as open source at the end of October and shipped 15 releases in the first 18 days. Opening the code paid off almost at once. A contributor [found](https://github.com/spacefarm-digital/sunlight/pull/2) that the Dock on macOS 15 and a current Xcode disagree about the pointer-authentication version of the code they produce, by one byte in the file header. The Dock refuses code that does not match. I would not have found that on my own Mac.

## 6. Probing becomes the method

Looking back after the launch, I saw a pattern. Every step that had worked began with a small experiment, like the 300 transforms. The steps that had cost the most time began with a sensible assumption about how macOS behaves. So I made the experiment the rule.

A probe is one file. It is a standalone program with no app around it. It asks the operating system exactly one question and prints the answer. The probes live in the repository beside the code, and each finding is written down with the macOS version it was measured on, because a point release can change the answer.

The probe I am happiest with unlocked a whole feature. I wanted windows to be usable while zoomed out, so you could press a button in a half-size window without entering it. My first design synthesised mouse events, mapped their coordinates through the zoom, and posted them to the app. Apps ignored them, because an app routes events by where its window really is.

So I asked a smaller question. What happens to a real click on a window that is drawn under a transform? The probe put a window at half size, clicked on it, and printed what arrived. The answer: the window server hit-tests through its own transforms. A real click on a scaled window reaches the app with correct coordinates inside the window.

That meant the feature needed no synthetic events at all. The canvas only has to step aside, by ignoring the mouse while the pointer is over a window’s content, and the system delivers the click. What was left to design was the rules: which presses belong to the window and which to the canvas.

Other probes settled questions I could not have reasoned my way to:

- **Where is a window?** The public window list reports a scaled window as drawn. The window server’s own bounds call reports it as the app has it. Accessibility agrees with the app, but does not know about a new window for its first 0.2 to 0.5 seconds. Knowing this, the code can say which source it trusts for which question.
- **Which kinds of capture mark a window?** macOS puts a purple pill in the title bar of a window that is being streamed. A one-shot capture leaves no mark. So a window is streamed only while it is hidden behind the canvas, and refreshed with single captures when it is about to come forward.
- **Does the window server know which window a sheet belongs to?** It does, and that answer later reshaped how Sunlight thinks about windows.

Over time each probe’s answer took the same path into the product.

<figure class="wm-fig">
<figcaption>Every fact about macOS takes the same path into the product</figcaption>
<div class="wm-fig-scroll">{% include posts/window-manager/probe-loop.svg %}</div>
</figure>

The loop keeps facts and code apart. When macOS changes, the probe says so, the fact is corrected in one place, and the rule that depends on it is the only code that has to move.

## 7. Teaching the app to explain itself

After the launch, Sunlight was running on Macs I would never see, next to apps I do not own. A probe tells you how the system behaves. It does not tell you what happened on someone else’s machine yesterday afternoon. For that, the app has to explain itself.

So I rewrote the log as a second interface. Every decision Sunlight makes writes one line that says what it decided and on whose word:

```
Kind: … is a companion: AXDialog, no zoom, no full screen, said in 41 ms
Attached: … settled at offset … as it opened
Hitch: 255 ms (going to the window an app focused › Accessibility: a window's frame)
```

The last line comes from a watchdog built into the app. It times every step of the main thread, and any step over 100 ms is written down. Every call into another process and every entry point runs inside a named scope, so a hitch reads as a path from what the user did to the call that was slow.

Those lines taught me the most important performance fact of the project. An Accessibility call looks like a function call, but it is a blocking request to another app’s main thread. An app that is busy sliding a sheet down does not answer for a quarter of a second. So the rule became: anything that asks another process a question happens off the main thread, and the canvas answers from what it last knew while it waits. In the first session after that change, 51 new windows and 15 sheets opened without one hitch.

The same log made it possible to run a release focused only on speed, and to report it honestly. I measured the first release and the new one the same way: on battery, with the same routine, reading the numbers from the app’s own log.

|  | Sunlight 0.1 | Sunlight 0.3 |
| --- | --- | --- |
| Round trip to the Dock per frame, median | 8.3 ms | 2.5 ms |
| Frames missed | 1.10% | 0.45% |
| Memory, steady | 175 MB | 124 MB |
| Memory, peak | 490 MB | 386 MB |

On a 120 Hz display a frame lasts 8.3 ms. So the first row is the difference between spending a whole frame waiting for the Dock and spending a third of one.

## 8. What a window really is

Up to this point Sunlight treated every window as a document: a rectangle with a title bar that gets its own place on the canvas. Real apps are messier. A save sheet is a window. So is an alert, a popover, a settings window, an open panel, a floating palette and a dropdown menu. Give each one its own place on the canvas and the layout falls apart.

I built two tools before changing any code. Window Zoo is a small test app that opens one of each kind of window on demand. The census is a probe that prints what the window server and Accessibility each say about every window on screen. Running one against the other gave me a table of facts:

| Window | Window server says | Accessibility says |
| --- | --- | --- |
| Sheet, popover, attached child | Has a parent: the window it belongs to | Not asked: the parent settles it |
| Alert on a window | Has a parent, two levels up | Not asked: the parent settles it |
| Settings window | No parent | A standard window that can neither zoom nor go full screen |
| Panel | No parent | A dialog |
| Dropdown or completion list | No parent | Not a standard window |
| Document window | No parent | A standard window with zoom and full screen |

From that table came four kinds of window, and one rule for where each goes. The classifier is a plain function. It takes what the two sources said and returns a kind, so it can be tested without a window server in sight.

The tools turned up two more facts that no documentation mentions. A window is first seen in the middle of its opening animation: a sheet is 32 points above where it will settle, and a popover starts as a speck 200 points from its final place. So anything that hangs from another window is measured again over its first second. And a closed window is not always gone. Several apps keep a closed window alive to reuse it later. Whether a window still exists now takes three witnesses: the window server’s list, the app’s own list, and whether Sunlight’s handle to it has died.

<figure class="wm-fig">
<figcaption>Two questions sort every new window into one of four kinds</figcaption>
<div class="wm-fig-scroll">{% include posts/window-manager/window-kinds.svg %}</div>
</figure>

Only a document ever moves the camera. The other three kinds stay with the window they belong to, which is what a person expects without ever thinking about it.

## 9. Building it with AI agents

There is one more part of the method, and it explains how a designer came to ship code that runs inside the Dock. I built Sunlight with AI coding agents doing most of the typing.

That changes what the work is. My part was deciding what to build, judging how it should feel, and giving the verdict with my hands on the trackpad. “It still blinks” is a report only a person at the machine can file. The agents’ part was everything that could be derived from evidence.

What I did not expect is that every practice in this post is also what makes agents effective. An agent cannot feel a hitch, but it can read a log line that names one. It cannot see a blink, but it can compute the brightness of every frame in a screen recording. A probe turns a guess about a private API into a fact that a person and an agent can both build on.

The tools I built to understand the system became the interface through which the agents understood it too. I now think that is the real skill in building this way: not prompting, but designing the loop of evidence that the work runs on.

## What comes next

The part of Sunlight I like least is the request to lower System Integrity Protection. Most people rightly will not do it. The capability the canvas needs is narrow: let an app the user has approved present another app’s live window under a transform, the way Mission Control does. With that, and with public events for a window’s life and its parent, a whole family of spatial interfaces could be built without going near the Dock. I would love to see it.

Until then, Sunlight is free and open source at [sunlight.software](https://sunlight.software). The code, the probes and a much longer account of how it works are on [GitHub](https://github.com/spacefarm-digital/sunlight).
