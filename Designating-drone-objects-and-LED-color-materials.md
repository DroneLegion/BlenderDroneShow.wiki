# Designating drone objects
To designate object as a swarm drone for animation checks, export and other operations, you need to enable `Swarm Drone` checkbox in `Object Properties` in `Properties` editor:

![image](https://user-images.githubusercontent.com/114808259/195084779-9614049a-91a0-4c15-87b1-9ac0dde0cf41.png)

When enabled, `Swarm Drone` panel also shows global coordinates, yaw (`z` rotation) and LED color of selected drone objects.

## Assignment operator
There is an operator to designate multiple objects at once. It is located in `Drone Show` panel in sidepanel (accessible via `N` shortcut). 
* Operator `Assign drones` will designate selected objects as drones.
* Operator `Select drones` will select all designated drone objects.

![image](https://user-images.githubusercontent.com/114808259/195085745-860b13e6-f868-4e57-ba61-c031e979a083.png)


# Designating LED color materials
To designate object material as LED color source, you need to enable `Drone show LED` checkbox in `Material Properties` in `Properties` editor:

![image](https://user-images.githubusercontent.com/114808259/195087305-d42a9e5d-dc89-46eb-bb15-676707ffd811.png)

Both node and non-node materials are supported. For node materials, following shaders are supported:
* `BSDF Principled`
* `Diffuse`
* `Emission`
