# Gradient Descent Algorithm
## Gradient Subgradient Descent
### Required Method:
**`fx(self, x1, x2)`**

Method to evaluate the function value. It needs to be able to accept both single input and vectorized input. In the case of vectorized input mutiple `x1` and `x2` of same shape is given, you need to give output in the same shape. 

> args:<br>
> &emsp; `x1`: `float` or `numpy.ndarray` (any shape) <br>
> &emsp; `x2`: `float` or `numpy.ndarray` (any shape)<br>
> return:<br>
> &emsp; `float` or `numpy.ndarray` (same shape as `x1` and `x2`) <br>

**`dfx(self, x1, x2)`**

Method to evaluate `fx`'s gradient or subgraident value. It only need to be able to accept float input. 

> args:<br>
> &emsp; `x1`: `float` <br>
> &emsp; `x2`: `float` <br>
> return:<br>
> &emsp; `float` <br>

## Gradient Subgradient Descent with Momentum
### Required Method:
**`fx(self, x1, x2)`**

Method to evaluate the function value. It needs to be able to accept both single input and vectorized input. In the case of vectorized input mutiple `x1` and `x2` of same shape is given, you need to give output in the same shape. 

> args:<br>
> &emsp; `x1`: `float` or `numpy.ndarray` (any shape) <br>
> &emsp; `x2`: `float` or `numpy.ndarray` (any shape)<br>
> return:<br>
> &emsp; `float` or `numpy.ndarray` (same shape as `x1` and `x2`) <br>

**`dfx(self, x1, x2)`**

Method to evaluate `fx`'s gradient or subgraident value. It only need to be able to accept float input. 

> args:<br>
> &emsp; `x1`: `float` <br>
> &emsp; `x2`: `float` <br>
> return:<br>
> &emsp; `float` <br>

## Projected Gradient Descent
### Required Method:
**`fx(self, x1, x2)`**

Method to evaluate the function value. It needs to be able to accept both single input and vectorized input. In the case of vectorized input mutiple `x1` and `x2` of same shape is given, you need to give output in the same shape. 

> args:<br>
> &emsp; `x1`: `float` or `numpy.ndarray` (any shape) <br>
> &emsp; `x2`: `float` or `numpy.ndarray` (any shape)<br>
> return:<br>
> &emsp; `float` or `numpy.ndarray` (same shape as `x1` and `x2`) <br>

**`dfx(self, x1, x2)`**

Method to evaluate `fx`'s gradient or subgraident value. It only need to be able to accept float input. 

> args:<br>
> &emsp; `x1`: `float` <br>
> &emsp; `x2`: `float` <br>
> return:<br>
> &emsp; `float` <br>