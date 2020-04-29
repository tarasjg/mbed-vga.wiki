# HSYNC
The horizontal sync signal was generated using a double edge controlled PWM output.  This is not supported natively by mbed OS, so it was necessary to configure directly at the register level.  Consider the following diagram to understand double edge control:

![](https://raw.githubusercontent.com/tarasjg/mbed-vga/master/double%20edge.png)

The PWM peripheral features a Timer Counter (TC) register at its heart.  Match registers are configured that can either manipulate the timer counter or the PWM output.  Match Register 0, or MR0, is used in this case as the TC reset register.  Before any of these registers are configured though, the PCLK of the PWM peripheral is set to CCLK (100MHz).  The prescaler (PR) defines when the TC increments.  More formally, the TC is incremented ever PR+1 cycles of PCLK.  Thus, PR is set to 3, yielding an increment frequency of the TC of 25MHz.  Since one clock is equivalent to one pixel, we can think of the TC as incrementing for every pixel displayed.

This makes things relatively simple.  MR0 is set to 800.  This is the amount of pixels (visible and in the blanking area) for each line.  This makes the PWM time reset every line.  Next MR2 and MR1 are set at the respective times that HSYNC drops low in the line.  Note that we trigger on MR2 and then MR1 since HSYNC is active low.

