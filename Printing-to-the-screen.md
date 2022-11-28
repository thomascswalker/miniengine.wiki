Printing to the screen is handled with the singleton `Printbuffer` class. This can be done with a call to `Printbuffer::debugPrintToScreen()`.

# Usage
Printing is done with an identical syntax to `std::format`.

# Example
```cpp
Printbuffer::debugPrintToScreen("This is a test.");
int x = 5;
Printbuffer::debugPrintToScreen("This is another test! %i", x);
```