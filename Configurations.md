# Core Modules

Visualization configurations of the core modules. All derived module that inherent from the core module will share the same configurations. However, some derived module will hard set some of the configuration to specific value.

## CvxOptViz
| **Name** | **Expected Value** | **Default** | **Description** |
|---|---|---|---|
| max_iter | int | 5 | Number of update to animate. A very large max_iter could take too long to render. |
| mode | Choice ('3d', '2d') | '3d' | Visualization mode, 3d mode will plot the optimization surface and user will be able to adjust camera. 2d mode will only plot the contour plot and lock camera at top-down angle. |
| num_level_set | int | 20 | Number of contour level to be drawn. |
| x0_range | [int, int] | [-2, 2] | Plotting range of x1, x-axis range will be proportional to this range. <br> **variable name subject to change to x1_range** |
| x1_range | [int, int] | [-2, 2] | Plotting range of x2, y-axis range will be proportional to this range. <br> **variable name subject to change to x2_range**|
| fx_range | [int, int] | [-3, 3] | Plotting range of fx, z-axis range will be proportional to this range. |
| fstar | int, float, None  | None | Minimum value of the function within plotting domain, if it is None, it will be auto compute through a grid search when creating contour surface. Unless you know the value or have other purpose, recommend to leave as None. |
| fmax | int, float, None | None | Maximum value of the function within plotting domain, if it is None, it will be auto compute through a grid search when creating contour surface. Unless you know the value or have other purpose, recommend to leave as None.  |
| min_log_level | int | -3 | Log distance between the fstar and inner most contour. i.e. the inner most level set/contour are plot at fstar+1e-3 |
| surface_opacity | 0 < float < 1 | 0.5 | The opacity of the optimization surface. |
| surface_resolution | 0 < int | 10 | The resolution of the optimization surface. Optimization surface are created using square. Larger resolution will give more detailed surface plot. However, it might take very long time to render. |
| x10 | int, float, None | None | Initial point for x1 |
| x20 | int, float, None | None | Initial point for x2 |
| verbose | bool | True | Output detailed information when rendering. |
| display_axes | bool | True | Whether to display axes. |
| anime | bool | True | Whether to enter the optimization loop. A good way to check your function surface without a long rendering. |
| cam_mode | Choice ('fixed', '3d_illusion', 'zaxis_rotation') | 'fixed' | Camera mode. <br> **fixed**: camera fixed in given location deciding using the following 3 setting <br> **3d_illusion**: dynamic camera setting, camera rotate around the initial point to create a 3d illusion <br> **zaxis_rotation**: dynamic camera setting, camera rotate around the z-axis. <br> dynamic camera will require longer to render, and it will use following 3 setting to determine the initial camera location. |
| fixed_cam_preset | Choice ('Q1', 'Q2', 'Q3', 'Q4', 'x0', 'x1') | 'Q4' | Static camera preset.<br> **Q1**, **Q2**, **Q3**, **Q4**: position at 45 degree at each quadrant, phi set to 45. <br> **x0**, **x1**: side view of each axis, **choices name subject to change to x1, x2**.  |
| cam_theta | int | None | The azimuthal angle i.e the angle that spins the camera around the Z_AXIS. It will overwrite fixed_cam_preset. |
| cam_phi | int | None | The polar angle i.e the angle between Z_AXIS and Camera through ORIGIN in radians. It will overwrite fixed_cam_preset. |
| iilusion_rate | float | PI/15 | The rate at which the camera rotation illusion should operate. |
| zaxis_rotation_rate | float | 1.0 | The rate at which the camera should rotate about the Z_AXIS. Negative rate means clockwise rotation. |
| animation_run_time | int, float | 1 | Number of second take to anime each update. |
| apply_constraints_2D | bool | False | Display feasible set on contour plot by set infeasible value to fmax. If constraints is not implemented NotImplementedError. |
| apply_constraints_3D | bool | False | Display feasible set on surface plot by set infeasible value to fmax. If constraints is not implemented NotImplementedError. |
| display_context | bool | False | Display numerical context information. If context is not implemented will throw a NotImplementedError. |


# Derived Module

## SubGradientDescent
| **Name** | **Expected Value** | **Default** | **Description** |
|---|---|---|---|
| step_size | int, float | 1 | Step size for each gradient update |

Predefined Core Configuration

| **Name** | **Value** | **Description** |
|---|---|---|
| apply_constraints_3D | False | This module does not support constrained problem. |
| apply_constraints_2D | False | This module does not support constrained problem. |

## SubGradientDescentWithMomentum
| **Name** | **Expected Value** | **Default** | **Description** |
|---|---|---|---|
| step_size | int, float | 1 | Step size for each gradient update |
| beta | float | 0.01 | Step size for each momentum update |

Predefined Core Configuration

| **Name** | **Value** | **Description** |
|---|---|---|
| apply_constraints_3D | False | This module does not support constrained problem. |
| apply_constraints_2D | False | This module does not support constrained problem. |
| display_context | False | Context has not implemented for this module.|

## ProjectedSubGradientDescent
| **Name** | **Expected Value** | **Default** | **Description** |
|---|---|---|---|
| step_size | int, float | 1 | Step size for each gradient update |

Predefined Core Configuration

| **Name** | **Value** | **Description** |
|---|---|---|
| apply_constraints_3D | True | This module only support constrained problem. |
| apply_constraints_2D | True | This module only support constrained problem. |
| max_iter | max_iter * 2 + 1| Increase number of iteration to account for initial projection step and projection update.|