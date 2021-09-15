###  TL;DR: It's because of the settings UI

The app needs to include a full UI platform to make even the simplest of little interfaces, since it's meant to be multiplatform.

***

Let's remember 3 things here about the purpose of this project:
* Multiplatform (Windows, macOS, Linux)
* Easy for anyone to use
* "Just works"

"Easy for anyone to use" in this case essentially means having a UI for any kind of configuration, and having one kinda goes against the "Multiplatform" requirement.

The reason why I'm using Python here is because of that first requirement, since it's not platform-dependent and I know it somewhat well. But Python is an interpreted language, so to make a completely independent executable with a Python script, PyInstaller needs to package a LOT of things inside the packaged app, like the Python executable and all the dependencies the app uses without a compiler to minimize to only what is completely essential. 

But that's not the biggest problem. The `discord_fm` executable itself is just 10 MB, how does the full app get to ~45 MB?

One of our dependencies is Qt, a UI framework/platform thingamajig that is also multi-platform. And because it needs to be simple for programmers to use **and** multi-platform, it abstracts many OS specific functions to Qt's own version. So, for example, I can simply type `QIcon("icon.png")` instead of spending 2 weeks figuring out what exact file formats and specifications each OS uses for window icons. Creating and rendering buttons, text boxes, check boxes and all interface widgets is also very platform dependent, so Qt needs to abstract all those things as well. In the end, you get a few gigabytes of pure code just to cover all functions of Qt (the full install size of Qt's SDK is 3.27 GB) and a small but significant portion of that code needs to be packaged with Discord.fm, even if we were to display just a tiny little "Hello World" window.

This is a rough estimate of the unpacked size of each part of the UI executable for Discord.fm v0.2.0:
* Python executables and standard library (~6 MB)
* 3rd party modules (including PySide6, aka Qt's module) (~25 MB)
* Qt libraries (~31 MB)
* Image assets for icons (52 KB)
* My own code (200 KB)

The last two being, as you can see, a very small portion of everything else.
I'll be doing what I can do to minimize size, including possibly switching to Tkinter for UI in the future and making PyInstaller share dependencies between the main and UI executables. But overall, given the requirements and my choice of platform and language, there's not *that* much I can do.