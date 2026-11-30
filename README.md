# Hi, I'm Jose

I've spent about three years building with AI. I take a real need, turn it
into a working tool, check that it does what it should, and write it up so
someone else can use it or keep it going.

## Start here

**[Cardputer Zero App Guide](https://prophet60191.github.io/m5stack-cardputer-zero-app-guide/)**: how I teach.
A practical guide to building native apps for the M5Stack Cardputer Zero, a
pocket Linux computer with a keyboard. It keeps three things apart: what M5Stack
officially provides, what I prefer, and what I've actually tested on hardware.
Start with the counter exercise, then build your own app from the
[App Shell](https://github.com/Prophet60191/m5stack-cardputer-zero-app-shell).
[Tick & Bell](https://github.com/Prophet60191/m5stack-cardputer-zero-tick-bell),
a timer and alarm app, is the worked example the guide walks through.

**[Mesh](https://github.com/Prophet60191/m5stack-cardputer-zero-mesh-app)**: how I build and verify.
A Meshtastic messaging client for the same device: a C++ interface and a
separate Python process that owns the radio. Every change runs C++ and Python
regression tests in CI, and hardware checks are recorded separately, so the
docs never present a desktop test as a device test. It's a release candidate,
not a store release yet.

**[Carceral Consultation](https://github.com/Prophet60191/carceral-consultation)**: how I build around people's needs.
I run workshops on incarceration, parole and clemency. I wanted the people in
the room to take part from their phones, so I built on the open-source
[Claper](https://github.com/ClaperCo/Claper) instead of starting from scratch.
To it I added breakout groups, an intro page people see before the start,
take-home materials, layouts that work on phones, and safer account handling.
It runs at [join.carceralconsultation.com](https://join.carceralconsultation.com),
and its README separates what Claper provides from what I added.

## How I build with AI: one example

While building the [App Shell](https://github.com/Prophet60191/m5stack-cardputer-zero-app-shell),
I tested forms in a desktop simulator, and it kept losing my place: after an
edit I was back at the start, with my half-typed entry gone. I pushed for the
preview to keep my work: the same window, page and selected row, and the same
draft text and cursor.

AI wrote most of the code. My part was deciding what "keep my place" had to
mean and making sure it was tested. Regression tests now swap the layout in a
running preview and check that the page, selection, draft and cursor survive.
Others check that a failed build leaves the last working preview open, and
that the watcher never opens a second window. I also checked it by hand.

The limits are written down too. Live updates cover the layout and row-style
files. Other changes need the preview reopened, and it then restores your place
from a checkpoint.

## Also

- Upstream contribution: [AppBuilder #25](https://github.com/CardputerZero/AppBuilder/pull/25),
  which carries an app's display name into Store metadata (open, awaiting review).
- Feedback is welcome: open an issue on any repo.
