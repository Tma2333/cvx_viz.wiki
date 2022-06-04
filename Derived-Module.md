# Index
- [Gradient Descent Algorithm](https://github.com/Tma2333/cvx_viz/wiki/Derived-Module#gradient-descent-algorithm)
  - [Gradient Subgradient Descent](https://github.com/Tma2333/cvx_viz/wiki/Derived-Module#gradient-subgradient-descent-%EF%B8%8F)
  - [Gradient Subgradient Descent with Momentum](https://github.com/Tma2333/cvx_viz/wiki/Derived-Module#gradient-subgradient-descent-with-momentum-%EF%B8%8F)
  - [Projected Gradient Descent](https://github.com/Tma2333/cvx_viz/wiki/Derived-Module#projected-gradient-descent-%EF%B8%8F)

# Gradient Descent Algorithm
## Gradient Subgradient Descent [⬆️](https://github.com/Tma2333/cvx_viz/wiki/Derived-Module#index)
```from cvx_viz import SubGradientDescent```
### Required Method:
**`fx(self, x1, x2)`**

Method to evaluate the function value. It needs to be able to accept both single input and vectorized input. In the case of vectorized input mutiple `x1` and `x2` of same shape is given, you need to give output in the same shape. 

> args:<br>
> &emsp; `x1`: `float` or `numpy.ndarray` (any shape) <br>
> &emsp; `x2`: `float` or `numpy.ndarray` (any shape)<br>
> return:<br>
> &emsp; `float` or `numpy.ndarray` (same shape as `x1` and `x2`) <br>
---

**`dfx(self, x1, x2)`**

Method to evaluate `fx`'s gradient or subgraident value. It only need to be able to accept float input. It must return a `numpy.ndarray` with 2 element to represent `array([dx1, dx2])` .

> args:<br>
> &emsp; `x1`: `float` <br>
> &emsp; `x2`: `float` <br>
> return:<br>
> &emsp; `numpy.array(shape (2,))` <br>

## Gradient Subgradient Descent with Momentum [⬆️](https://github.com/Tma2333/cvx_viz/wiki/Derived-Module#index)
```from cvx_viz import SubGradientDescentWithMomentum```
### Required Method:
**`fx(self, x1, x2)`**

Method to evaluate the function value. It needs to be able to accept both single input and vectorized input. In the case of vectorized input, multiple `x1` and `x2` of same shape is given, you need to give output in the same shape. 

> args:<br>
> &emsp; `x1`: `float` or `numpy.ndarray` (any shape) <br>
> &emsp; `x2`: `float` or `numpy.ndarray` (any shape)<br>
> return:<br>
> &emsp; `float` or `numpy.ndarray` (same shape as `x1` and `x2`) <br>
---

**`dfx(self, x1, x2)`**

Method to evaluate `fx`'s gradient or subgraident value. It only need to be able to accept float input. It must return a `numpy.ndarray` with 2 element to represent `array([dx1, dx2])` .

> args:<br>
> &emsp; `x1`: `float` <br>
> &emsp; `x2`: `float` <br>
> return:<br>
> &emsp; `numpy.array(shape (2,))` <br>


## Projected Gradient Descent [⬆️](https://github.com/Tma2333/cvx_viz/wiki/Derived-Module#index)
```from cvx_viz import ProjectedSubGradientDescent```
### Required Method:
**`fx(self, x1, x2)`**

Method to evaluate the function value. It needs to be able to accept both single input and vectorized input. In the case of vectorized input, multiple `x1` and `x2` of same shape is given, you need to give output in the same shape. 

> args:<br>
> &emsp; `x1`: `float` or `numpy.ndarray` (any shape) <br>
> &emsp; `x2`: `float` or `numpy.ndarray` (any shape)<br>
> return:<br>
> &emsp; `float` or `numpy.ndarray` (same shape as `x1` and `x2`) <br>
---

**`dfx(self, x1, x2)`**

Method to evaluate `fx`'s gradient or subgraident value. It only need to be able to accept float input. It must return a `numpy.ndarray` with 2 element to represent `array([dx1, dx2])` .

> args:<br>
> &emsp; `x1`: `float` <br>
> &emsp; `x2`: `float` <br>
> return:<br>
> &emsp; `numpy.array(shape (2,))` <br>
---

**`constraints(self, x1, x2)`**

Method to evaluate the constraints. Return `True` if the point is feasible, return `False` if the point is not feasible. It needs to be able to accept both single input and vectorized input. In the case of vectorized input, multiple `x1` and `x2` of same shape is given, you need to give output in the same shape with Boolean elements. 

> args:<br>
> &emsp; `x1`: `float` or `numpy.ndarray` (any shape) <br>
> &emsp; `x2`: `float` or `numpy.ndarray` (any shape)<br>
> return:<br>
> &emsp; `bool` or `numpy.ndarray(bools)` (same shape as `x1` and `x2`) <br>
---

**`proj2feasible(self, x1, x2)`**

Method to project (`x1`, `x2`) to the feasible set. It only need to accept float as input, and return a tuple of 2 floats as output.

> args:<br>
> &emsp; `x1`: `float` <br>
> &emsp; `x2`: `float` <br>
> return:<br>
> &emsp; `(float, float)` <br>