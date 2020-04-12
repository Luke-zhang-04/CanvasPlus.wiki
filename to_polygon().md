# CanvasPlus.to_polygon(), or CanvasPlus.poly() #
Since a rectangle can't be properly rotated, it must be converted into a polygon first. This way, it can be rotated freely.
```python
def to_polygon(self, obj:int) -> int
```
Also,
```python
poly = to_polygon
```
## Example: ##
```python
from tkinter import Tk
from canvasplus import CanvasPlus
root = Tk()

canvas = CanvasPlus(root, width=800, height=800, background = "white")
canvas.pack()

polyRect = canvas.create_rectangle(100, 100, 200, 200, fill="#f7a8c6", width=0)
polyRect = canvas.poly(polyRect)
canvas.rotate(polyRect, 150, 150, 6, unit = "r")

rect = canvas.create_rectangle(100, 100, 200, 200, fill="blue", width=0)
canvas.rotate(rect, 150, 150, 6, unit = "r")

canvas.update()
canvas.mainloop()
```
![Screen Shot 2020-03-30 at 5 48 41 PM](https://user-images.githubusercontent.com/55749227/77965304-b41e9300-72ae-11ea-92f3-f6d11fbcb74f.png)