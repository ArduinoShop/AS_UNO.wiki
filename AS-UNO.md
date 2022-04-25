## AS-UNO-8 WIKI

A picture is worth a 1000 words they say:

Note the lack of a crystal, USB Serial chip, and LEDs.

* No crystal - This board uses the Internal Oscillator of the ATmega328P - 
available in 1, 2, 4 and 8MHz options. I strongly suggest that you use
MCUdude's [MiniCore](https://github.com/MCUdude/MiniCore) board package - JSON file is at https://mcudude.github.io/MiniCore/package_MCUdude_MiniCore_index.json

* No USB Serial - The female header at the end of the board is to accept a CP2102 USB-UART module.  This will allow you to upload sketches just like a regular UNO or Nano, but doesn't drain you battery once it is removed.  It also provides regulated +5 and 3V3.

* No LEDs - There are pads to install a 3mm Power LED and 'L' LED to the right of the MCU. For if you don't want to waste juice on pretty lights.