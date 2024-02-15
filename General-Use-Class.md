# General Use Class

This group of classes represent minimal objects needed for multiple path planners to work. Objects from other classes can be used instead of this as long as they have the sufficient attributes

## Point
Any movable object in the xy plain.

### Attributes
* Point.x - The current x position of the point
* Point.y - The current y position of the point

### Example
```python
from NeonPathPlanning import Point

P1 = Point(1, 2.4) # for an object at x = 1 and y = 2.4
```

## Field
The dimensions and origin of the field.

### Attributes
* Field.w - The width of the field
* Field.h - The height of the field
* Field.o_x - The x coordinate of the field's origin
* Field.o_y - The y coordinate of the field's origin

### Example
```python
from NeonPathPlanning import Field

F = Field(1, 2, -0.5, -1) # for a field where x = [-0.5, 0.5] and y = [-1, 1]
```

### Presets
* `VSSS = Field(1.3, 1.5, 0, 0)`