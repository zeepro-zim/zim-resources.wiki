Here are pointers to the most popular Zeepro Zim resources.

# The Onboard Print Server
ZeeproShare is the onboard print server running on the Allwinner A10-based CubieBoard on the left side of the printer's base.
Zeeproshare is buggy and limited and has some dependencies on Zeepro cloud services that are beginning to go offline.  ZeeproShare is published on Github, but it's mostly useful for reference.
The most popular approach to replacing the print server is using OctoPrint, an open-source and well-supported project that has many of the same features.  The easiest way to do this is to completely replace the CubieBoard with a Raspberry Pi running a preconfigured OctoPrint server. 
Joe Doubek has posted a [tutorial](https://youtu.be/oa5vwvJ2eY4) on setting this up.

# The Onboard Controller
The onboard controller is a Marlin/Ramps board with slight customizations.  Zeepro has published their Marlin on GitHub, and user jpodius has an updated fork.

Presets for Printing Software
Simplify3D
