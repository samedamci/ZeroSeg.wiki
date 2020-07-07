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
