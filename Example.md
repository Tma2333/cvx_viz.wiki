# Notebook

Check out [`demo.ipynb`](https://github.com/Tma2333/cvx_viz/blob/main/demo.ipynb). 

1. You can run it on [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Tma2333/cvx_viz/blob/main/demo.ipynb). You need to run first two cells to install extra dependencies (**restart the runtime after fist cell**) and getting the repository. 

2. Run it on a local IPython Kernel after following [installation](https://github.com/Tma2333/cvx_viz/wiki/Installation) guide. 

# Visualization Script

After following [installation](https://github.com/Tma2333/cvx_viz/wiki/Installation) guide. You can run the following command to render the animation in `visualization` folder.

**Himmelblau's Function**
```
manim -pql himmelblau.py Himmelblau
```
**L1 norm**
```
manim -pql l1norm.py L1norm
```
**Quadratic**
```
manim -pql quadratic.py Quadratic
```
**Constrained Quadratic**
```
manim -pql quadratic_pgd.py QuadraticPGD
```
