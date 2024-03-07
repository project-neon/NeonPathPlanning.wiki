# Uni-Vector Field
![image](https://github.com/project-neon/NeonPathPlanning/assets/45352137/bbedcfb3-34be-4521-85e4-95df9995713c)

The uni-vector algorithm returns a vector with norm 1 that represents the desired direction to follow at a given point.
This implementation is based on Kim D.-H. Kim J.-H. Kim Y.-J. Seow K.-T. Soccer Robotics.

# NeonPathPlanning.UnivectorField(n, rect_size=0, field=None, field_margin=0.0525)
An implementation of the uni vector field path planning algorithm

The UnivectorField will generate vector that guides a given point to the target so that it gets there with an angle
directed at the guiding point. This algorithm is also capable of contouring obstacles and generating a rectangle
behind the target where the vectors have the save directions as the target-guide vector.

Parameters

>     n : float
>         Constant the related to how much the path will avoid hitting the target from the wrong direction
>     rect_size : float
>         The base side size of the rectangle behind the target where all the vectors are the same angle of the target-guide line
>     field : Field, optional
>         The size and origin of the field
>     field_margin : float, optional
>         The size of the field margin in which a repulsion vector filed will be applied

## Methods
### NeonPathPlanning.UnivectorField.add_obstacle(pos, radius):
Add one obstacle

Parameters
>     pos : Point
>         Obstacle center x and y coordinates, any object with x and y parameters works
>     radius : float
>         The radius of the obstacle avoidance field

Returns
>     pos : object
>         The identifier of the obstacle created

### NeonPathPlanning.UnivectorField.del_obstacle(*args, all=False):
Delete any amount of obstacles

Parameters
>     args : list of object
>         a variable amount of obstacles to be deleted`
>     all : bool
>         whether to delete all obstacles

### NeonPathPlanning.UnivectorField.set_target(target, guide, guide_type='p'):
Defines the target position and a guiding point

Parameters
>     target : Point
>         Target x and y coordinates,  any object with x and y parameters works
>     guide : Point or float
>         Either guide point x and y coordinates or the desired target hitting angle
>     guide_type : {'p', 'a'}
>         Type of guide given position or angle

### NeonPathPlanning.UnivectorField.compute(p):
Calculate the desired angle for the given position

Parameters
>     p : Point
>         The position for which the angle will be calculated, any object with x and y parameters works

Returns
>     angle : float
>         The angle of the vector in the field at the given position