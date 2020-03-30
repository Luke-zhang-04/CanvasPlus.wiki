Welcome to the CanvasPlus wiki!

Here you will find the functionalities of Canvas Plus

To start, set up with what you normally would, with one change; instead of the Canvas class, use the imported CanvasPlus class
``` python
from canvasplus import CanvasPlus
from tkinter import Tk

root = Tk()
canvas = CanvasPlus(
    root, width = 800, height = 800, background = "white"
)
canvas.pack()
canvas.update()
```