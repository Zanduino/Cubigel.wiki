## TimerISR();

This function is not meant to be used outside of the class, it is the actual interim interrupt vector used in the library. Due to the way that the Arduino IDE and libraries work, this must be declared as a public function in order for the ISR to function correctly.

***

### Example:

    -none-
