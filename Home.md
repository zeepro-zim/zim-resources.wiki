Here are pointers to the most popular Zeepro Zim resources.

# The Proprietary Cartridges
The Zeepro Zim checks for proprietary filament cartridges, but it's not hard to bypass. Unplugging the limit switch near the bottom filament drive motor will avoid the printer complaining that filament is missing, but it still expects to read information from the RFID tag in the cartridges.  The simplest way is to leave at least the bottom plate from a cartridge (containing the RFID tag) in contact with the YET-MF2 MiFare reader.
Even if you do this, you will need to update the information on the tag using the following pages:
- `http://[yourZimIPAddress]/cartridge/left` - Left cartridge RFID update page
- `http://[yourZimIPAddress]/cartridge/right` - Right cartridge RFID update page 

Finally, there are several filament spool holders you can print out from [Thingiverse](http://www.thingiverse.com/search?q=zim+spool&sa=).

If you're not replacing ZeeproShare, you may want to build a cartridge emulator so that you don't have to keep going to the internal web page to update the filament details when using third-party filament reels.  User jpodius has designed an Arduino-based [cartridge emulator](http://zeeproforums.technobly.com/t/zim-rfid-emulator/242), and the [Arduino software](/jpodius/Zim-Emu) for it is hosted here on GitHub.

# The Onboard Print Server
ZeeproShare is the onboard print server running on the Allwinner A10-based CubieBoard on the left side of the printer's base.
Zeeproshare is buggy and limited and has some dependencies on Zeepro cloud services that are beginning to go offline.  ZeeproShare is [published](/Zeepro/zeeproshare) on Github, but it's mostly useful for reference.
The most popular approach to replacing the print server is using OctoPrint, an open-source and well-supported project that has many of the same features.  The easiest way to do this is to completely replace the CubieBoard with a Raspberry Pi running [OctoPi](/guysoft/OctoPi), a preconfigured OctoPrint server. 
Joe Doubek has posted a [tutorial](https://youtu.be/oa5vwvJ2eY4) on setting this up.

# The Onboard Controller
The onboard controller is a Marlin/Ramps board with slight customizations.  Zeepro has [published](https://github.com/Zeepro/marlin-zeepro) their Marlin on GitHub, and user jpodius has an [updated fork](https://github.com/jpodius/marlin-zeepro).  The fork currently has the RFID stuff removed and a few bug fixes and optimizations.

# The Zeepro Hotend (Heating Block and Nozzle)

The stock Zim nozzle is no longer available for replacement; it was only available from one Chinese manufacturer who has since discontinued it. It screws into the stock heater block using British Standard Brass (26tpi) ½" threading. While the published nozzle diameter spec shows 0.35mm (and the [default Slic3r settings] (http://zeeproforums.technobly.com/t/good-prints-and-settings/235) use this figure), Zeepro Forums user [Insomnia](http://zeeproforums.technobly.com/users/insomnia/activity) reports that it's actually .4mm.

The heating block is a custom part that fits the ½" BSB threading.

A replacement heating block that fits a standard 6mm nozzle was created by Insomnia and is (usually) available on [3dprintermods.com](http://www.3dprintermods.com), with a 6mm/.4mm nozzle.  For more information see the [relevant thread](http://zeeproforums.technobly.com/t/custom-hot-ends-for-the-zim/) on the Zeepro Forums.

# Presets for Printing Software
- Simplify3D
- Slic3r
- OctoPi
- Cura
- MatterControl
- Photoshop