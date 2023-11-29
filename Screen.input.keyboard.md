An event for handling keyboard input
When a key is pressed it fires passing in 1 argument of the keycode of the key pressed

the keycode is in ascii which you can reference any online chart to find

to convert from ascii to character use chr
```py
onKey(key):
    chr(key) #converts from ascii code to character

screen.input.keyboard.subscribe(onKey)
```