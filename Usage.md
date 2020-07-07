# Coding Basics

## Imports 

Recommended way to import modules:
```py
from ZeroSeg import screen, Button
```
* `screen` \
Main object to control screen.
* `Button` \
Class to control buttons.

## Sample program
```py
from ZeroSeg import screen

screen.show_message("HELLO")
```

# Classes
### `Button()`

#### Example usage
```py
b_left = Button("left")
b_right = Button("right")

while True:
    if b_left.pressed():
        screen.write_text("LEFT")
    elif b_right.pressed():
        screen.write_text("RIGHT")
```

### Arguments
* `button: str` \
Accepted values: `"left"`, `"right"`. 

### Methods
* `pressed()` \
Get state of button. \
Returns: `bool`.

# `screen` Object Methods
### `clear()`
Clear all displayed content on screen.
#### Example usage
```py
screen.clear()
```
---------
### `brightness()`
Change screen brightness.
#### Example usage
```py
screen.brightness(7)
```
#### Arguments
* `intensity: int` \
Accepted values: `int` 0 - 15. 
---------
### `write_char()`
Print any character (`str`) on any position.
#### Example usage
```py
screen.write_char("A")
```
#### Arguments
* `char: str` \
Accepted values: any `str` character. \
Default value: `None`.
* `position: int` \
Accepted: values: `int` 1 - 8.
* `dot: bool` \
Show dot next to character. \
Default value: `False`.
* `redraw: bool` \
Force a redraw of all buffer items. \
Default value: `True`.
---------
### `write_number()`
Similar to `write_char()` but for numbers.
#### Example usage
```py
screen.write_number(1)
```
#### Arguments
* `value: float` \
Accepted values: any `float` number (will be displayed as rounded `int`).
* `base: int` \
Default value: 10. \
* `decimal_places: int` \
Number of places after comma. \
Default value: 1. \
* `zero_pad: bool` \
Fill padding with zeros. \
Default value: `False`.
* `left_justify: bool` \
Justify to left part of screen. \
Default value: `False`.
---------
# Work in progress...