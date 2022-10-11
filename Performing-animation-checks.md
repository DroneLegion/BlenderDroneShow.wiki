# Checks parameters 
![image](https://user-images.githubusercontent.com/114808259/195085745-860b13e6-f868-4e57-ba61-c031e979a083.png)

* `Show detailed warnings` - when enabled, warnings will include detailed logs with frame ranges and drone objects names.
* `Checks LEDs` - when enabled, will produce warnings if there are errors during
* `Speed limit` - when checkbox enabled, will produce warnings if drone speed exceeds provided speed value
* `Distance limit` - when checkbox enabled, will produce warnings if any drones are closer to each other than provided distance value

# Performing check
Operator `Check animation` will perform checks with specified parameters.
Upon completion, info notification will appear in the bottom bar of Blender:

![image](https://user-images.githubusercontent.com/114808259/195092681-b5171c95-2d3d-435e-a409-98880caf3ff3.png)

You can click on it to open `Blender Info Log` window where all detailed warnings are logged:

![image](https://user-images.githubusercontent.com/114808259/195092769-514961e1-0504-4db4-b05b-a0a5eb6ffc2a.png)
