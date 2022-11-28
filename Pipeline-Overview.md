# Platform
The engine uses the [Win32](https://learn.microsoft.com/en-us/windows/win32/) API to display to a window (in Windows, of course). Because of this, some methods and values found in the Application and Framebuffer classes are windows-specific.

At some point in the future I plan to investigate supporting other platforms (Linux, MacOS, etc.)

# Renderer steps
The engine is designed to follow a similar API experience to OpenGL but with some more boiler-plate classes built-in by default.

## Diagram
![](https://github.com/thomascswalker/miniengine/blob/cb6d05ebc100012e547d1767e9a5586202f461ef/images/pipeline_diagram.png)

## Application
The `Application` class handles the main render loop as well as the integration with the Win32 display. 