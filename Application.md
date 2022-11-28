The `Application` class handles the main render loop as well as the integration with the Win32 display.

# Construction
It is a singleton class which is obtained from invoking `Application::getInstance()`.

# Initialization
This function sets up all of the boilerplate Win32 code to create a new window. Here we also instantiate a new `Framebuffer` object.

# Render loop
The main render loop is housed in `Application::run()`.

# Input
The `Application` class also handles user inputs. At the moment, these are handled via static global variables. When an input is held down (keyboard or mouse button) or moved (mouse movement or mouse middle wheel), each frame will account for this change and also account for the time the previous frame took to render. This allows for a decoupling of per-frame updating from the current FPS.

```cpp
double newTime = getCurrentTime();
m_deltaTime = newTime - m_currentTime;
m_currentTime = newTime;
```