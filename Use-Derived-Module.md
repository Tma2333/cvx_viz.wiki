# Simple Use

In general, Manim is design to create single-use script that render one specific animation. Then Manim Render-er take in your `Scene` (The core module is a `Scene` class) and execute the `construct` command. To change the configuration you will need to directly overwrite class variable. Here is a script that create a minimum visualization in Jupyter Notebook using IPython magic method with `SubGradientDescent`. 
```Python
%%manim -ql SubGradientDescent
import numpy as np
from cvx_viz import SubGradientDescent

def fx(self, x1, x2):
    fx = 0.1*((x1**2 + x2 - 1.1)**2 +  (x1 + x2**2 - 0.7) **2)
    return fx
    
def dfx(self, x1, x2):
    dx1 = 0.1 * (4 * x1 * (x1**2 + x2 - 1.1) + 2 * (x1 + x2**2 - 0.7))
    dx2 = 0.1 * (2 * (x1**2 + x2 - 1.1) + 4 * x2 * (x1 + x2**2 - 0.7))
    return np.array([dx1, dx2])

SubGradientDescent.fx = fx
SubGradientDescent.dfx = dfx
```

**Explanation**:
```Python
%%manim -ql SubGradientDescent
```
This is Manim IPython magic method that render the animation within that cell. `%%manim` is IPython magic method call the manim module. In `-ql`, `q` stand for quality, and `l` stand for low. `-ql` render a low quality animation (480P, 15 FPS). `SubGradientDescent` is the rendering target. This object must be a subclass of one of the manim `Scene`. 

```Python
import numpy as np
from cvx_viz import SubGradientDescent
```
Import necessary library. Derived module `SubGradientDescent` is a subclass of core module `CvxOptViz`, which itself is a subclass of `manim.ThreeDScene`. 

```Python
def fx(self, x1, x2):
    fx = 0.1*((x1**2 + x2 - 1.1)**2 +  (x1 + x2**2 - 0.7) **2)
    return fx
    
def dfx(self, x1, x2):
    dx1 = 0.1 * (4 * x1 * (x1**2 + x2 - 1.1) + 2 * (x1 + x2**2 - 0.7))
    dx2 = 0.1 * (2 * (x1**2 + x2 - 1.1) + 4 * x2 * (x1 + x2**2 - 0.7))
    return np.array([dx1, dx2])
```
`SubGradientDescent` require you to overwrite `fx` and `dfx` methods. `fx` is a method to evaluate the function value you wish to plot. `dfx` is a method to evaluate the gradient or subgradient value of the function. As you might notice, this method are a class method. Since you are directly overwrite the class method, it is necessary to include `self` as part of argument. You can find the minimum requirement to use this derived module [here](https://github.com/Tma2333/cvx_viz/wiki/Derived-Module). Note: `fx` need to be able process both single `float` input or an `np.ndarray` vectorized input. 

```Python
SubGradientDescent.fx = fx
SubGradientDescent.dfx = dfx
```
Overwrite the corresponding method. 


# Configuration

# Rendering
## Create Rendering Script
### Use IPython Magic

### Use Manim CLI



