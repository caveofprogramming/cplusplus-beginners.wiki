The final project in this course uses SDL, a popular cross-platform graphics library.

C+++ libraries are often not easy to get working (C++ is a challenging language!). Configuring SDL for your platform might take some googling and experimentation.

[Here are some instructions](https://www.caveofprogramming.com/c-for-complete-beginners/setting-up-sdl-windows.html) that might help you if you're using Windows.

On Windows, you may need to add `#define SDL_MAIN_HANDLED` before including SDL.h

On the Mac, you might find [this YouTube video](https://www.youtube.com/embed/EQyAjNMjMkM?ecver=1) helpful. When I created the course, I could not get an approach using the Mac SDL "framework" to work and formed the impression that it was buggy at the time. But as you can see in this video from August 2017, whether it worked before or not (maybe I was just doing something wrong), it works now.



Since the OSX is a UNIX-like system, you can also take the approach I used myself for the course, and just make sure your app can find the SDL headers and links with the correct library.

On both Windows and Mac (and Linux), unless you succeed in statically linking the SDL API (in other words, building all the SDL code into your executable directly -- not recommended by the creators of SDL), you'll need to make sure the dynamic library is somewhere your app can find it. Dynamic libraries contain code that your program finds when it runs. They typically have the extension .dll on Windows, .so on Linux, and .dylib or .so on the Mac. Just having them in the same directory as your app, or in the project folder in Eclipse, may well do the trick.