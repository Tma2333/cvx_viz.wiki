# Workflow

## Check the plot before commit to full rendering

It is frustrating to take a long time to render a full animation and find you are not quite happy with camera angle or range of your function. You can "preview" the animation using the following method: 
1. Setting `anime` to `False` will only render a image. Surface and contour plot is created while optimization process is disable. It is fast way to check if you are happy with configuration like camera angle or surface plot setting. 
2. Render your animation in low quality first.
3. Render with smaller surface resolution.
4. Render with fixed camera. 

## Working with Jupyter Notebook

When working with Jupyter Notebook, you might have different cells that create different animation. For example

**Cell 1**
```Python
%%manim -ql SubGradientDescent
import numpy as np
from cvx_viz import SubGradientDescent

def fx(self, x1, x2):
    ...

def dfx(self, x1, x2):
    ...

SubGradientDescent.fx = fx
SubGradientDescent.dfx = dfx
SubGradientDescent.anime = False
```
**Cell 2**
```Python
%%manim -ql SubGradientDescent

def fx(self, x1, x2):
    ...

def dfx(self, x1, x2):
    ...

SubGradientDescent.fx = fx
SubGradientDescent.dfx = dfx
```
If you run Cell 2 after Cell 1, Cell 2's anime will also be set to False. Since the configuration is changed via overwriting class variable, the `SubGradientDescent.anime` is already be set to `False` when you run Cell 1. If you do not restart the kernel, `SubGradientDescent.anime` is still `False`. When you make different cell with different animation, do not rely on the default setting, because you might overwrite the variable in one of earlier cell. 
