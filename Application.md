The `Application` class handles the main render loop as well as the integration with the Win32 display.

# Construction
It is a singleton class which is obtained from invoking `Application::getInstance()`.

# Initialization
This function sets up all of the boilerplate Win32 code to create a new window. Here we also instantiate a new `Framebuffer` object.

# Render loop
The main render loop is housed in `Application::run()`.