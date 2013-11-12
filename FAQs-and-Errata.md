####Frequently Asked Questions

##### The view models appear too large. Can you fix them?
Unfortunately, this would require manually scaling/adjusting the meshes. As I'm not an artist and lack the skill to re-model a fairly significant amount of the game this is probably not going to get fixed any time soon.

That said, if you are an artist and would like to undertake such a thing, feel free to email me about it.


##### Do you have any plans to support Linux or OS X?
This answer has two parts:
- Linux support is broken at this time due to the changes necessary to support the Oculus Rift. I would like to re-add this at some point, but time constraints and the general twitchyness of X11's multimonitor support (necessary to support the Oculus Rift) have made this a lower priority.
- OS X is probably never going to be supported. The official source code for Quake 2 never included proper OS X support, so it would take a very significant amount of effort to implement it from scratch.

That said - I would ideally love to support either, and would be more than happy to merge in a pull request for either. If I get a chance after Christmas/New Year, I may take a stab at either moving to SDL2/GLEW instead of platform specific code or at least restoring Linux support, but no promises.

##### I encountered a bug, can you fix it?

Sure! Email me about it and I'll see what I can do.

##### Can you add feature `xyz`?

Possibly. Email me about it and I'll see what I can do. Right now my schedule is pretty full, but I'll see what I can do.

####Errata

Currently unresolved errata:
- Aim modes 2 and 4 currently have problems with improper orientation/rotations after dying/teleporting in multiplayer, or loading a save game in single player. Unfortunately, the way that the Quake II netcode works makes this nearly impossible to fix at this time.
- Linux is unsupported at this time, although it might be in the future. The changes necessary to support the Oculus Rift guarantee that it is currently broken. If I have time I'll tidy it up for a future release, or if someone wants to submit a patch for it I would gladly merge it. 

The following errata should be fixed in current builds. If you experience them, please file a bug report:
- KMQuake II (and Quake II) was designed to work with older GPU's and as such significant number of the graphical effects are processed executed on the CPU instead of on the GPU. While this generally means it runs well on modest hardware, the downside is that a few of the enhanced graphics options can cause performance problems at high resolutions even on systems with high end GPU's.
- KMQuake II has an issue where messing around with the console during the loading screen either halts loading until you hit the escape key a couple times, or causes the program to crash due to something in the sound subsystem. I haven't been able to figure out the cause yet, so in the mean time try to avoid using the console during the loading screen.
