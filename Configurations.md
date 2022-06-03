# Core Modules

Visualization configurations of the core modules. All derived module that inherent from the core module will share the same configurations. However, some derived module will hard set some of the configuration to specific value.

## CvxOptViz
| **Name** | **Expected Value** | **Default** | **Description** |
|---|---|---|---|
| max_iter | int | 5 | Number of update to animate. A very large max_iter could take too long to render. |
| mode | Choice ('3d', '2d') | '3d' |  |
| num_level_set | int | 20 |  |
| x0_range | [int, int] | [-2, 2] |  |
| x1_range | [int, int] | [-2, 2] |  |
| fx_range | [int, int] | [-3, 3] |  |
| fstar | int, float, None  | None |  |
| fmax | int, float, None | None |  |
| min_log_level | int | -3 |  |
| surface_opacity | 0 < float < 1 | 0.5 |  |
| surface_resolution | 0 < int | 10 |  |
| x10 | int, float, None | None |  |
| x20 | int, float, None | None |  |
| verbose | bool | True |  |
| display_axes | bool | True |  |
| anime | bool | True |  |
| cam_mode | Choice ('fixed', '3d_illusion', 'zaxis_rotation') | 'fixed' |  |
| fixed_cam_preset | Choice ('Q1', 'Q2', 'Q3', 'Q4', 'x0', 'x1') | 'Q4' |  |
| cam_theta | int | None |  |
| cam_phi | int | None |  |
| animation_run_time | int, float | 1 |  |
| iilusion_rate | float, None | None |  |
| zaxis_rotation_rate | float, None | None |  |
| apply_constraints_2D | bool | False |  |
| apply_constraints_3D | bool | False |  |
| display_context | bool | False |  |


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