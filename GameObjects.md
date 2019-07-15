# What are GameObjects?
A GameObject is a rectangle, circle, or image that the game renders on the screen. There are several types for your need.

# The GameObjectManager class
This class is used to add and remove GameObjects from the game render.
```python
GameObjectManager.add(obj)
GameObjectManager.remove(obj)
```

## Rectangles
The rectangle class is used to create rectangles. To set it's properties you can use it's methods.
```python
rect = Rectangle().setColor([255, 0, 0]).setPosition([250, 250]).setSize([40, 40])
```
![Image of the rectangle](https://i.imgur.com/vrt9il5.png)

## Circles
Create a circle using the circle class.
```python
circ = Circle().setColor([0, 255, 0]).setPosition([250, 250]).setRadius(40)
```
![Image of a circle](https://i.imgur.com/dHJamQY.png)

## Text
Create a text gameobject using the text class.
```python
txt = Text().setPosition([250, 250]).setColor([0, 0, 255]).setText("Hello World!").setTextSize(20)
```
`setFont()` - Set the font of the text.  
![Image of the text](https://i.imgur.com/HXilPh5.png)