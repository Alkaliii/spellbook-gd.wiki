<img width="1280" height="144" alt="repo_header2" src="https://github.com/user-attachments/assets/a74518d8-f7da-4754-b855-7fee6115be65" />

# Procedural Idyllic Slash 
- ✅ Spatial
- ✅ Canvas Item

> ![psi_cosmic](https://github.com/user-attachments/assets/5efa2eee-7705-41c3-99f4-f88ff002e135)

> <sup>fig.1 | Cosmic Slash 3D</sup>

## Overview
This shader can procedurally generate a shape using a combination of SDFs, masking, and distortion. The shader can sweep / dissolve the generated shape across it's UV to generate a slashing effect.

### Usage Summary
1. Place the shader on a square surface like a quad MeshInstance or ColorRect and use polar coordinates.
2. Place the shader on a custom surface like the mesh in **fig.2**

> <img width="512" alt="image" src="https://github.com/user-attachments/assets/0fc3b2c2-a503-4cfc-a5a1-fa6128f1e60d" />

> <sup>fig.2 | Custom Mesh for Slash Effect </sup>

> [!NOTE]
> Regarding usage method 2, the UV on the mesh needs to be properly prepared.

Method 1 is a bit simpler can be achieved entirely within Godot but the slash form will be restricted. Method 2 provides you more freedom regarding the shape of the slash and is more conventional for a stylized slash effect.

## Uniforms
See sidebar for an index of all Uniforms belonging to this shader.

## Uniform Descriptions
### Texture Size
vec2 | Canvas Item | 🔎`shader_parameters`
> Set this value to the size of the canvas item the shader has been applied to. This allows it to perform certain resizing transformations correctly.


### Progress
float | Both | 🔎`animation`
> This value manually controls of the animation state of the shader and any configured drivers. It only works when `derive_progress` is set to `<1>progress`.

### Derive Progress
int(enum) | Both | 🔎`animation`
> This value controls what runs the animation state of the shader.

| int | key | description |
| --- | --- | --- |
| 0 | **Time** | Shader animates using `TIME` |
| 1 | **Progress** | Shader animates using `progress` uniform |
| 2 | **Lifetime** | Shader animates using particle lifetime, `INSTANCE_CUSTOM.y` |

### Ease Progress
int(enum) | Both | 🔎`animation`
> This value controls the interpolation of the value running the shader animation.

| int | key | description |
| --- | --- | --- |
| 0 | **Custom Ease** | Interpolates using CurveTexture set in `custom_ease` uniform |
| 1 | **Ease In** | Exponential Ease In |
| 2 | **Linear** | Linear |
| 3 | **Ease Out** | Exponential Ease Out |
| 4 | **Ease In Out** | Exponential Ease In and Out |

### Custom Ease
sampler2D( suggested: CurveTexture ) | Both | 🔎`animation`
> This value is read and used to interpolate the shader animation when the `ease_progress` uniform is set to `<1>custom_ease`.

### Time Scale
float | Both | 🔎`animation`
> This value controls the speed at which the shader animates when the `derive_progress` uniform is set to `<0>time`.

### Mesh Wide Mask
sampler2D( suggested: Black and White Image ) | Both | 🔎`shape`
> This value masks the image produced by the shader. It is not subject to distortions or adjustments.

### Apply Mwm
int(enum) | Both | 🔎`shape`
> This value controls how `mesh_wide_mask` is applied in the shader.

| int | key | description |
| --- | --- | --- |
| 0 | **On Both** | `mesh_wide_mask` influences ALBEDO (image color) and ALPHA (image transparency) |
| 1 | **On ALPHA** | `mesh_wide_mask` influences ALPHA only. |
| 2 | **On ALBEDO** | `mesh_wide_mask` influences ALBEDO only. |

### Final Base Pow
float | Both | 🔎`shape`
> This value modifies adjustments to the image, specifically `base_mask`, by passing it through a `pow()` function.

### Polarize UV
int(bool) | Both | 🔎`shape/adjustments`
> This value toggles the usage of polar coordinates for most parts of the shader.

### Polarize Settings
vec4 | Both | 🔎`shape/adjustments`
> This value controls the polar distortion. `.xy` control the center position of the polarization. `.z` controls zoom and `.w` controls repetition.

### Polar Rot Deg
float | Both | 🔎`shape/adjustments`
> This value controls the rotation of the polar distortion.

### Fisheye UV
vec2 | Both | 🔎`shape/adjustments`
> This value controls the application of fisheye distortion to the shader image. The shader can interpolate between `.x` and `.y`.

### Fisheye Origin
vec4 | Both | 🔎`shape_adjustments`
> This value controls the center of the fisheye distortion when it's being applied to the shader image. The shader can interpolate between `.xy` and `.zw`.
