# Widget Windows #
Creating widgets onto the canvas used to be a pain. Now, it's easier and takes just 1 method to do so.
Using the provided methods also simplify the process greatly, making it more beginner-friendly.
For information on tkinter widgets, take a look at [effbot.org](http://effbot.org/tkinterbook/tkinter-index.htm#class-reference)
***
## Table of Contents ##
1. [Button](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_button)
2. [Checkbutton](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_checkbutton)
3. [Entry](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_entry)
    - [Getting Values from an Entry on Click](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#getting-values-from-an-entry-on-click)
4. [Frame](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_frame)
5. [Label](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_label)
6. [LabelFrame](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_labelframe)
7. [Listbox](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_listbox)
8. [PanedWindow](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_panedwindow)
9. [RadioButton](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_radiobutton)
10. [Scale](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_scale)
11. [Scrollbar](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_scrollbar)
12. [Spinbox](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_spinbox)
***
## Important Note: ##
**kwargs are automatically allocated to the correct element, i.e background will be "allocated" towards the widget while "anchor" will be allocated to the window creation
***
## create_button() ##
Puts a button on the canvas
```python
from typing import Tuple
from numbers import Real
from tkinter import Button
def create_button(self, x: Real, y: Real, **kwargs) -> Tuple[int, Button]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

#button that prints "Hello world!" on click
canvas.create_button(
    400, 400, text = "my_button", highlightbackground = "blue", anchor = "center", command = print("Hello world!")
)

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 4 33 06 PM](https://user-images.githubusercontent.com/55749227/78072544-4e451080-736d-11ea-9116-88daa264acae.png)
***
## create_checkbutton() ##
Puts a checkbutton on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import Checkbutton
def create_checkbutton(self, x: Real, y: Real, **kwargs) -> Tuple[int, Checkbutton]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

#checkbutton that is activated by defualt
_, checkbutton = canvas.create_checkbutton(
        400, 400, anchor = "center", bg = "brown", fg = "white", text = "My Checkbutton"
)
checkbutton.toggle()

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 4 38 24 PM](https://user-images.githubusercontent.com/55749227/78072996-0c689a00-736e-11ea-84d7-28edcd3afae7.png)

***
## create_entry() ##
Puts an entry box on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import Entry
def create_entry(self, x: Real, y: Real, **kwargs) -> Tuple[int, Entry]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk, StringVar

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

content = StringVar()
canvas.create_entry(400, 400, anchor = "center", textvariable = content, fg = "black", bg = "white")
content.set("a default value")

canvas.update()
canvas.mainloop()

```
![Screen Shot 2020-03-31 at 6 20 49 PM](https://user-images.githubusercontent.com/55749227/78080497-5c4e5d80-737c-11ea-9c29-19fce5307291.png)

### Getting Values from an Entry on Click ###
A use for the Entry and Button widgets is to submit a form when a button is clicked.
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk, StringVar

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

#create an entry and set it's default value
content = StringVar()
canvas.create_entry(400, 400, anchor = "center", textvariable = content, fg = "black", bg = "white")
content.set("Hello, world!")

#create button to print the value in the previously created entry
canvas.create_button(
    400, 425, anchor = "center", text = "button", width = 50, highlightbackground = "green",
    command = lambda e = content: print(e.get())
)

canvas.update()
canvas.mainloop()
```
This implementation acheives a simillar outcome
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk, StringVar

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

def output(var):
    print(var.get())

#create an entry and set it's default value
content = StringVar()
canvas.create_entry(400, 400, anchor = "center", textvariable = content, fg = "black", bg = "white")
content.set("Hello, world!")

#create button to print the value in the previously cretaed entry
canvas.create_button(
    400, 425, anchor = "center", text = "button", width = 50, highlightbackground = "green",
    command = lambda e = content: output(e)
)

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 7 00 24 PM](https://user-images.githubusercontent.com/55749227/78082798-e3520480-7381-11ea-93fc-29646b1c2420.png)
<br>When the button is clicked:
<br>stdout:
```stdout
Hello world!
```

***
## create_frame() ##
Puts a frame widget on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import Frame
def create_frame(self, x: Real, y: Real, **kwargs) -> Tuple[int, Frame]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

canvas.create_frame(
    400, 400, anchor = "center", text = "My frame", height = 100, width = 200,
    bg = "black", fg = "white", highlightbackground = "black"
)

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 7 28 53 PM](https://user-images.githubusercontent.com/55749227/78084331-dd5e2280-7385-11ea-9e6c-db2d0f6a1946.png)
***
## create_label() ##
Puts a label on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import Label
def create_label(self, x: Real, y: Real, **kwargs) -> Tuple[int, Label]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

canvas.create_label(
    400, 400, font = ("Times", "24"), fg = "black", bg = "green",
    text = "Hello World!", anchor = "center"
)

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 7 32 20 PM](https://user-images.githubusercontent.com/55749227/78084492-58bfd400-7386-11ea-8f6a-e393d3279bd9.png)
***
## create_labelframe() ##
Puts a label frame on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import LabelFrame
def create_labelframe(self, x: Real, y: Real, **kwargs) -> Tuple[int, LabelFrame]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

canvas.create_labelframe(
    400, 400, font = ("Times", "24"), fg = "black", bg = "green",
    anchor = "center", width = 100, height = 200
)

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 7 37 02 PM](https://user-images.githubusercontent.com/55749227/78084733-00d59d00-7387-11ea-9489-05f5d37a4f78.png)
***

## create_listbox() ##
Puts a listbox on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import Listbox
def create_listbox(self, x: Real, y: Real, **kwargs) -> Tuple[int, Listbox]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

_, listbox = canvas.create_listbox(
    400, 400, font = ("Times", "24"), fg = "black", bg = "green",
    anchor = "center"
)

for item in ["one", "two", "three", "four"]:
    listbox.insert(-1, item)

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 7 54 01 PM](https://user-images.githubusercontent.com/55749227/78085587-6034ac80-7389-11ea-8df0-8ca52cfd6e98.png)
***
## create_panedwindow() ##
Puts ____ on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import PanedWindow
def create_pannedwindow(self, x: Real, y: Real, **kwargs) -> Tuple[int, PanedWindow]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk, Label

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

_, window = canvas.create_panedwindow(400, 400)
top = Label(window, text="top pane")
window.add(top)

bottom = Label(window, text="bottom pane")
window.add(bottom)

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 8 21 44 PM](https://user-images.githubusercontent.com/55749227/78086874-4006ec80-738d-11ea-80d9-04e4966a34ed.png)
***
## create_radiobutton() ##
Puts a radio button on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import Radiobutton
def create_radiobutton(self, x: Real, y: Real, **kwargs) -> Tuple[int, Radiobutton]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk, StringVar

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

counter = 0

MODES = [
    ("Option 1", "1"),
    ("Option 2", "2"),
    ("Option 3", "3"),
    ("Option 4", "4"),
]

content = StringVar()
content.set("1") # initialize

for text, mode in MODES:
    button = canvas.create_radiobutton(
        400, 400+counter*25, text = text, variable = content, value = mode, anchor = "center"
    )
    counter += 1

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 8 33 15 PM](https://user-images.githubusercontent.com/55749227/78087364-dab3fb00-738e-11ea-852d-5d838e60c514.png)
***
## create_scale() ##
Puts scale on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import Scale
def create_scale(self, x: Real, y: Real, **kwargs) -> Tuple[int, Scale]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

canvas.create_scale(
    400, 400, anchor = "center", from_ = 0, to = 100,
    bg = "black", fg = "white"
)

canvas.update()
canvas.mainloop()
```
![screen_recording](https://user-images.githubusercontent.com/55749227/78087733-07b4dd80-7390-11ea-820f-5ede438fd3a4.gif)
***
## create_scrollbar() ##
Puts a scrollbar on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import Scrollbar
def create_scrollbar(self, x: Real, y: Real, **kwargs) -> Tuple[int, Scrollbar]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

canvas.create_scrollbar(400, 400, anchor = "center", bg = "black")

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 8 47 05 PM](https://user-images.githubusercontent.com/55749227/78087979-ca9d1b00-7390-11ea-8785-f10fb3984ee5.png)
***
## create_spinbox() ##
Puts a spinbox on the canvas
```python
from numbers import Real
from typing import Tuple
from tkinter import Spinbox
def create_spinbox(self, x: Real, y: Real, **kwargs) -> Tuple[int, Spinbox]
```
### Example: ###
```python
from CanvasPlus import CanvasPlus
from tkinter import Tk

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

canvas.create_spinbox(400, 400, from_ = 0, to = 100)

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 8 50 41 PM](https://user-images.githubusercontent.com/55749227/78088148-4b5c1700-7391-11ea-93a4-ef262744df0b.png)