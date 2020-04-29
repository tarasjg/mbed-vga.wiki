# Demo
While studied heavily, issues with linked list control limited the implementation of a fully featured DMA->I2S pixel line.  On-the-fly clock reconfiguration for the VSYNC signal also proved troublesome.  

Despite this, software was created that does create a valid VGA signal recognized by monitors.  While poor practice, wait commands were used as a temporary hack to create the VSYNC signal.  The pixel line was simply held high.