# Time is of the essence
Out of the box, the LPC1768 has an internal clock speed of 96MHz (CCLK or PLL0).  The peripheral clock divider of the LPC1768 only supports four configurations: 
* 00 -> PCLK = CCLK/4
* 01 -> PCLK = CCLK
* 10 -> PCLK = CCLK/2
* 11 -> PCLK = CCLK/8
The bits, when written to a PCKLSELx register, define the peripheral clock.  The I2S peripheral does not have a prescaler (some peripherals feature a 32 bit prescaler) but it must operate at ~25MHz.  CCLK/4 out of the box is 24MHz, which won't work.

![](https://raw.githubusercontent.com/tarasjg/mbed-vga/master/clock%20diagram.png)

To remedy this, the main PLL (PLL0) is reconfigured to 100MHz.  This is done by running a PLL initialization routine that reconfigured the N and M divider values of PLL0 to realign on 100MHz.  PLL0 operation is shown in the figure below.