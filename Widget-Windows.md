# Widget Windows #
Creating widgets onto the canvas used to be a pain. Now, it's easier and takes just 1 method to do so.
Using the provided methods also simplify the process greatly, making it more beginner-friendly.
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
8. [Menu](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_menu)
9. [PanedWindow](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_panedwindow)
10. [RadioButton](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_radiobutton)
11. [Scale](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_scale)
12. [Scrollbar](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_scrollbar)
13. [Spinbox](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_spinbox)
14. [Text](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_text_widget)
15. [Toplevel](https://github.com/Luke-zhang-04/CanvasPlus/wiki/Widget-Windows#create_toplevel)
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
<br>For more on tkinter button, go to [https://effbot.org/tkinterbook/button.htm](https://effbot.org/tkinterbook/button.htm)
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
<br>For more on tkinter checkbutton, go to [https://effbot.org/tkinterbook/checkbutton.htm](https://effbot.org/tkinterbook/checkbutton.htm)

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

canvas.create_frame(
    400, 400, anchor = "center", text = "My frame", height = 100, width = 200,
    bg = "black", fg = "white", highlightbackground = "black"
)

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-31 at 7 28 53 PM](https://user-images.githubusercontent.com/55749227/78084331-dd5e2280-7385-11ea-9e6c-db2d0f6a1946.png)

## create_label() ##
## create_labelframe() ##
## create_listbox() ##
## create_menu() ##
## create_panedwindow() ##
## create_radiobutton() ##
## create_scale() ##
## create_scrollbar() ##
## create_spinbox() ##
## create_text_widget() ##
## create_toplevel() ##