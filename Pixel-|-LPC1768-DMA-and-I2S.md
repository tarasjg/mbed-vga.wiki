# Pixel Data
As touched on briefly, the SSPx peripherals of the LPC1768 were found not suitable to support a truly continuous bitstream.  Formal documentation for the phenomenon was not found, but it was observed that a 1 cycle dead zone occurred between words - not only in data but in clock too.  It is speculated that this is because the SSP does not have its own transmit buffer, thus requiring a 1 cycle load command to connect the next word to be transmitted to the peripheral.  An example can be seen in the figure below, see the gaps in the CLK signal:

![](https://raw.githubusercontent.com/tarasjg/mbed-vga/master/ssp%20gaps.png)

I2S, since it is designed for audio, is specifically designed to ensure continuity in the bitstream.  

