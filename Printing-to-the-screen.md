Printing to the screen is handled with the singleton `Printbuffer` class. This can be done with a call to `Printbuffer::debugPrintToScreen()`.

# Usage
Printing is done with an identical syntax to `std::format`.

# Example
```cpp
// Printing just a string
Printbuffer::debugPrintToScreen("This is a test.");

// Printing a formatted string with an argument
int x = 5;
Printbuffer::debugPrintToScreen("This is another test! %i", x);
```