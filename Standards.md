Stick to using these standards!

# Units
* Acceleration: pixels/second^2
* Speed: pixels/second
* Dimensions: pixels
* Time: seconds
* Angles: radians.
* Mass: gravitational acceleration in pixels per second per second. 

More standards to come!

# Performance tips

* Don't use save() and restore(), rather just put the changed settings back to what they were before. 
* Use integers for sprite coordinates wherever possible
* Pre-render/cache to in-memory canvases for minimizing redraws. 
* Use prototypes for objects!