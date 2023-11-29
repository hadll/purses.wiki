Purses is a framework built ontop of the curses python library which itself is built ontop of the ncurses C library.

Purses differs from curses by offering a simpler experience with built in threads which handle input and update loops

to create a window use the purses.Screen() class
```py
import purses

w = 20
h = 20

screen = purses.Screen((w,h))
```

Alternatively you can automatically size the window to the terminal using

```py
import purses

screen = purses.Screen()
```

The second method is recommended as making the screen larger than the available space will cause a crash

you then need an update loop for your code to run in, this can be a thread, subprocess or a loop (or anything that stops the program from completing)

```py
import purses

screen = purses.Screen()

while True:
    screen.draw_fill(0)
    screen.draw_str(0,0,"Hello, World!")
    screen.refresh()
```