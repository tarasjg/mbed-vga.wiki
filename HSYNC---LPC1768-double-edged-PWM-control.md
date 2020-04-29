# HSYNC
The horizontal sync signal was generated using a double edge controlled PWM output.  This is not supported natively by mbed OS, so it was necessary to configure directly at the register level.  Consider the following diagram to understand double edge control:
