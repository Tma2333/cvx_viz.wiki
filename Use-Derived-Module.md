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
`SubGradientDescent` require you to overwrite `fx` and `dfx` methods. `fx` is a method to evaluate the function value you wish to plot. `dfx` is a method to evaluate the gradient or subgradient value of the function. 

As you might notice, this method are a class method. Since you are directly overwrite the class method, it is necessary to include `self` as part of argument. You can find the minimum requirement to use this derived module [here](https://github.com/Tma2333/cvx_viz/wiki/Derived-Module). Note: `fx` need to be able process both single `float` input or an `np.ndarray` vectorized input. 

```Python
SubGradientDescent.fx = fx
SubGradientDescent.dfx = dfx
```
Overwrite the corresponding method. 


# Configuration

To create better visualization, you can modify the default visualization configuration by overwriting the class variable*. 

```Python
SubGradientDescent.max_iter=10
SubGradientDescent.x10 = -1.91
SubGradientDescent.x20 = 1
SubGradientDescent.step_size = 1
SubGradientDescent.mode = '2d'
SubGradientDescent.verbose = False
SubGradientDescent.display_context = True
```
In this example, `max_iter` determine how many update step to animate. `x10` and `x20` is the initialization of the optimization variable. `step_size` is the step size for gradient descent. `mode` is set to 2d visualization mode. `verbose=False` disable informational output and only display the rendered animation. `display_context=True` enables the numerical context render.

The detail list of configuration can be found [here](https://github.com/Tma2333/cvx_viz/wiki/Configurations). 

*You are actually creating these class variables. The core module will check if necessary variables is created if not it will create them with the default value.

# Rendering
If you wish to disable manim rendering output you can add following to your code:
```Python
from manim import *
config.verbosity = "WARNING"
```
## Prepare Rendering Script
### Use IPython Magic
```Python
import numpy as np
from cvx_viz import SubGradientDescent

def fx(self, x1, x2):
    ...
    
def dfx(self, x1, x2):
    ...

SubGradientDescent.fx = fx
SubGradientDescent.dfx = dfx
```
When use IPython Magic in a IPython Cell or Jupyter Notebook, you only need to import the derived module and overwrite the necessary abstract method.
### Use Manim CLI
```Python
import numpy as np
from cvx_viz import SubGradientDescent

def fx(self, x1, x2):
    ...
    
def dfx(self, x1, x2):
    ...

SubGradientDescent.fx = fx
SubGradientDescent.dfx = dfx

class EMPTYCLASS(SubGradientDescent):
    pass
```
If you wish to create standalone script that use manim CLI to render, you need to additionally create an empty class that inherent from the derived module. This class will be your rendering target. Three are multiple such scripts in `visualization` directory. 

## Render the animation

The rendered video will be saved under `media` folder. 

### Use IPython Magic
First make sure to put `import manim`, or even `from manim import *` in a cell and evaluate it. However, when you import the derived module, `manim` is usually already evaluated. Then the usage is as follow:

Usage in line mode:
```Python
%manim [CLI options] MyAwesomeScene
```
Usage in cell mode:
```Python
%%manim [CLI options] MyAwesomeScene

class MyAweseomeScene(Scene):
    def construct(self):
        ...
```

### Use Manim CLI
Usage of CLI:
```
manim [OPTIONS] FILE [SCENES]
```
For example: 

`MyAweseomeScene` is the empty scene we created above. 
```
manim [OPTIONS] MyAweseomeSceneScript.py MyAweseomeScene
```

### Useful CLI options

| **Option** | **Description** |
|---|---|
| `-q, --quality [l\|m\|h\|p\|k]` |  Render quality at the follow resolution framerates, respectively: 854x480 15FPS, 1280x720 30FPS, 1920x1080 60FPS, 2560x1440 60FPS, 3840x2160 60FPS | 
| `-o, --output_file TEXT` | Specify the filename(s) of the rendered scene(s).|
| `--format [png\|gif\|mp4\|webm\|mov]` | Format of output file. |
| `-p, --preview` | Preview the Scene's animation. OpenGL does a live preview in a popup window. Cairo opens the rendered video file in the system default media player.|
| `--renderer [cairo\|opengl]` | Select a renderer for your Scene. |
| `-f, --show_in_file_browser` | Show the output file in the file browser. |

Some of this option might not be applicable for IPython Magic method. See full list of CLI option [here](https://docs.manim.community/en/stable/tutorials/configuration.html#a-list-of-all-cli-flags)