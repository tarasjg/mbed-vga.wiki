# VGA

VGA (Video Graphics Array) is a graphics standard that can effectively be driven by three signals: a pixel data line, a horizontal sync line, and a vertical sync line.  For color, the pixel data line can be split into 3 - consisting of red, blue, and green components of the pixel.  The horizontal sync line (HSYNC) is active low, and triggers at the end of each line in order to communicate to the monitor when the end of line has occurred.  Similarly, the vertical sync line (VSYNC) communicates when the frame has completed.

Released in 1987, the VGA standard was designed to support CRT monitor technology.  As such, very specific timing was chosen for the HSYNC and VSYNC signals to allow for the the display's electron guns to initialize for another line.  Analog in nature, these timing requirements are synthetically required by modern digital monitors.  Due to this, modern monitors actually have tighter timing tolerances than their vintage CRT predecessors. 

### The Pixel Line

