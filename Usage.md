# Coding Basics

```py
from ZeroSeg import screen

screen.show_message("HELLO")
```

# Buttons

```py
from ZeroSeg import screen, Button

b_left = Button("left")
b_right = Button("right")

while True:
    if b_left.pressed():
        screen.write_text(1, "LEFT")
    elif b_right.pressed():
        screen.write_text(1, "RIGHT")
```