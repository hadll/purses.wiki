An event which is fired when a click is detected on the screen.

It passes 3 arguments as values
```py
-> ((mouse_x, mouse_y), button, event_type)
```
button values are
1 - left
2 - right
3 - middle

event_type values are
"up" - when the mouse is released
"down" - when the mouse is pressed

**Event type does not function on windows due to a win_curses bug**

**On windows clicks are only detected when clicking and releasing on different pixels**
