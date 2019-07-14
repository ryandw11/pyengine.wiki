# Imports
First import in pyengine
```python
import pyengine
```
It is recommended to import in all classes you need
```python
from pyengine import *
```

# Creating the game
The PYEngine class is the main class for the engine. The first thing you want to do is create the variable to create the PYEngine class. To do that you use the PYEngineBuilder class. The minimum you need is this:
```python
engine = PYEngineBuilder().build()
```
However PYEngineBuilder has methods you can use to adjust the settings.
```python
engine = PYEngineBuilder([300, 300]).setTitle("The Title of the GUI").setBackground((255, 255, 255)).setSpeed(100).build()
```
`PYEngineBuilder()` - Initializes the class. The [300, 300] is the size of the window. This parameter is required.  
`setTitle()` - Sets the title of the window.  
`setBackground()` - Sets the backgound color of the window (uses valid pygame colors)  
`setSpeed()` - Sets the speed of the game. (Recommend is 100, default is 45)  
`build()` - Creates the PYEngine class.

# Adding in objects
Next you want to add in your GameObjects. See the GameObjects section for more information.

# Adding in you event listeners
PYEngine uses event listeners as a way to communicate. View the event listeners section for more info.

# Starting you game
This should be the very last thing in you python file. Nothing can go after it or it will not work!
```python
engine.start()
```

# Complete File
```python
from pyengine import *

engine = PYEngineBuilder([500, 500]).setTitle("The Title of the GUI").setBackground((255, 255, 255)).setSpeed(100).build()

player = Rectange().setPosition([300, 300]).setColor([0, 0, 255])
GameObjectManager.add(player)

def onUpdate(event):
    print("Called")

EventHandler.addHandler("UpdateEvent", onUpdate)

engine.start()
```