You can find the official installation guide [here](https://docs.manim.community/en/stable/installation.html). However, in this project the a conda environment files are provided to simplify the installation process. You only need to install a Latex distribution manually and rest of dependency are handle through conda. 

# Requirement

**Conda**: see how to install conda [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html). 

# Windows

1. Download and install [MiKTeX](https://miktex.org/download) or other LaTeX distribution
2. Create Manim conda enviroment
```
conda env create -f environment.yml
conda activate cvx_viz
```

# Mac (Not tested)

1. Manim CE official document recommend [MacTeX](http://www.tug.org/mactex/). If you wish to use other distribution, check out the official [guide](https://docs.manim.community/en/stable/installation/macos.html#optional-dependencies). Download and install MacTeX from the website or install via Homebrew by running:
```
brew install --cask mactex-no-gui
```

2. Create Manim conda enviroment
```
conda env create -f environment.yml
conda activate cvx_viz
```

# Linux (Not tested)

1. Install a LaTeX  distribution using the following instruction from official guide. 
> You can use whichever LaTeX distribution you like or whichever is easiest to install with your package manager. Usually, [TeX Live](https://www.tug.org/texlive/) is a good candidate if you don’t care too much about disk space. Should you choose to work with some smaller TeX distribution like [TinyTeX](https://yihui.org/tinytex/). 
2. Create Manim conda enviroment
```
conda env create -f environment.yml
conda activate cvx_viz
```
# Colab

No installation needed. Follow instruction in [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Tma2333/cvx_viz/blob/main/demo.ipynb)