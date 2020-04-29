*

* VGA has a total of 15 pins. for this project, we combine Red, Green, Blue signal to a single Mbed pin(p5). this way it will be able to display white text on the screen. (picture below of combination of RGB and VGA connector pinout).
![](https://github.com/tarasjg/mbed-vga/blob/master/RGB.png)
![](https://github.com/tarasjg/mbed-vga/blob/master/pin%20out.png)

*VGA monitor is display text by using pixel by pixel method. By organizing the output signal to the alphabet using a Mbed library, we can display a text message on the monitor. 
 (the connection between the Mbed and VGA cable using the pinout below)
![](https://github.com/tarasjg/mbed-vga/blob/master/VGA-mbed.png)

* Once everything is set up, use function vga_putchar can display the full character set available, see below picture for code and a demo video showing how it works on the Mbed with all available character displays.