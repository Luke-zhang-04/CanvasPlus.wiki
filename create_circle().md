# CanvasPlus.create_circle() #
create_oval kinda sucks (ngl); it is much more intuitive to use this method.
```python
from numbers import Real
def create_circle(self, x: Real, y: Real, radius: Real, **kwargs) -> int
```

Creates a circle with the centre ```x```, ```y```, and a radius, rather than ```create_oval(x1, y1, x2, y2, **kwargs)```, which can be unintuitive to use in many situations.

## Example: ##
```python
from tkinter import Tk
from canvasplus import CanvasPlus

root = Tk()
canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

canvas.create_circle(300, 300, 100, fill = "black", outline = "green", width = 3)
canvas.create_circle(300, 100, 75, fill = "#373737", outline = "red")
canvas.create_circle(500, 500, 5, fill = "blue", outline = "grey50", width = 1)

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-30 at 2 12 29 PM](https://user-images.githubusercontent.com/55749227/77946689-ba9e1200-7290-11ea-8d83-a287ffffc3ee.png)