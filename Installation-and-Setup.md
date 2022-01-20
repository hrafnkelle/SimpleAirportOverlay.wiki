Get the latest version from the [release section](https://github.com/hrafnkelle/SimpleAirportOverlay/releases) of this repo. There should be a zip file there that contains an .exe that you run. Remember to unzip/extract all files from the zip before trying to run the .exe.

When you run it you will get a new icon in your systray

The nearest airport is the written to a file. If you create a Text source in OBS and point it to that file you can have the code for the nearest airport always showing on your screen.

It will create a closestairports.txt file that you can point OBS to

Right clicking on the systray icon gives you a menu to copy the path of the file.

When the contents of the file change, so will the text in the text source, then just style the text source to your liking.

This tools assumes you have Litte Navmap installed and set up. It hooks into the database it has indexed from MSFS
if something goes wrong there is an overlay.log file that you can get hints from