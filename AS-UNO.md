## AS-UNO 16/20 WIKI

A picture is worth a 1000 words they say:

Note the lack of a USB Serial chip, and LEDs.

* Pads for a crystal are provided. - It is intended for use with a 16MHz or 20MHz crystal. I strongly suggest that you use
MCUdude's [MiniCore](https://github.com/MCUdude/MiniCore) boards package if using other than the default 16MHz of the Arduino IDE - JSON file is at https://mcudude.github.io/MiniCore/package_MCUdude_MiniCore_index.json
To keep timing correct the Arduino IDE need to be informed of the crystal frequency that you are using.  You can do this yourself by changin 1 line in _"boards.txt"_..  OR.. the abovementioned boards package gives you drop down menus from the _"Tools"_ menu.  One of my boards.txt files has these lines:

  `# uno.build.f_cpu=16000000L`

  `uno.build.f_cpu=20000000L`

  you can see where I commented out the existing 16MHz and replaced it with 20MHz.

* No USB Serial - The female header at the end of the board is to accept a CP2102 USB-UART module.  This will allow you to upload sketches just like a regular UNO or Nano, but doesn't drain you battery once it is removed.  It also provides regulated +5 and 3V3.

* No LEDs - There are pads to install a 3mm Power LED and 'L' LED to the right of the MCU. Giving you the choice to waste juice on pretty lights.