# LPC1768 Hardware
Referring back to the VGA page, in order to create a VGA signal, a device must be capable of the following:
* Output an arbitrary bitstream at ~25MHz (pixel line)
* Generate a high frequency, time accurate, out-of-phase periodic pulse (horizontal sync)
* Generate a low frequency, time accurate, out-of-phase periodic pulse (vertical sync)

The ARM Cortex-M3 microprocessor within the LPC1768 microcontroller is not capable of such a feat, but, through the use of the integrated peripherals and RAM of the LPC1768, it is.

