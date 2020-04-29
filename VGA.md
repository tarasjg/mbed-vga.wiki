# VGA
VGA (Video Graphics Array) is a graphics standard that can effectively be driven by three signals: a pixel data line, a horizontal sync line, and a vertical sync line.  For color, the pixel data line can be split into 3 - consisting of red, blue, and green components of the pixel.  The horizontal sync line (HSYNC) is active low, and triggers at the end of each line in order to communicate to the monitor when the end of line has occurred.  Similarly, the vertical sync line (VSYNC) communicates when the frame has completed.

Released in 1987, the VGA standard was designed to support CRT monitor technology.  As such, very specific timing was chosen for the HSYNC and VSYNC signals to allow for the the display's electron guns to initialize for another line.  Analog in nature, these timing requirements are synthetically required by modern digital monitors.  Due to this, modern monitors actually have tighter timing tolerances than their vintage CRT predecessors. 

### The Pixel Line
As the electron gun scans across the monitor, the pixel line commands what color and brightness it should output.  While the scan is continuous, this pixel data is supplied discretely.  For a monitor mode of 640x480 pixels at 60Hz, the rate in which the pixel data is supplied is 25.175MHz. This is called the pixel clock.  Consider the diagram below:

![pixel line diagram](https://raw.githubusercontent.com/tarasjg/mbed-vga/master/pixel%20line.png)

During the scan, the voltage of the pixel line is varied between 0.7V and 0.0V.  This controls brightness.  Near the end of the line, there is a blanking period.  This is where the horizontal sync pulse occurs.  Almost all modern monitors require the pixel line to be low during this period, but for some older CRT monitors this is not an issue.  

### HSYNC
As previously mentioned, the horizontal sync pulse occurs during the blanking period of the pixel line.  It does not, however, occur for the duration of the blank period.  HSYNC has specific timing within the blanking period to communicate resolution information and synchronization information - as well as allow the electron gun time to point back at the right side of the screen.  The time in-between the start of the blanking period and the start of the HSYNC active low pulse is called the **front porch** whereas the time following the HSYNC pulse is called the **back porch**.  Consider the diagram below:
![hsync line diagram](https://raw.githubusercontent.com/tarasjg/mbed-vga/master/hsync%20line.png)
For the case of 640x480 60Hz, the front porch is 16 pixels long, the HSYNC pulse is 96 pixels long, and the back porch is 48 pixels long.  This corresponds to 0.62us, 3.81us, and 1.91us, respectively.  

### VSYNC
VSYNC operates similarly as HSYNC, but since it occurs at the end of the frame, it in defined by line time rather than pixel time.  For the case of 640x480 60Hz, the front porch is 10 lines, VSYNC pulse is 2 lines, and the back porch is 33 lines.  Or rather, 0.31ms, 0.064ms, and 1.05ms.

### The Big Picture
![](https://raw.githubusercontent.com/tarasjg/mbed-vga/master/big%20picture%20display.jpg)

Diagrams courtesy of Scott Larson of the DigiKey eewiki.