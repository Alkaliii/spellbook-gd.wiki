<img width="640" height="144" alt="repo_header3" src="https://github.com/user-attachments/assets/647b4366-d095-4474-b8c1-7989568eace4" />

# 🌌Procedural Idyllic Slash 
- [x] Spatial
- [x] Canvas Item

> ![psi_cosmic](https://github.com/user-attachments/assets/5efa2eee-7705-41c3-99f4-f88ff002e135)

> <sup>fig.1 | Cosmic Slash 3D</sup>

## Overview
This shader can procedurally generate a shape using a combination of SDFs, masking, and distortion. The shader can sweep / dissolve the generated shape across it's UV to generate a slashing effect. In addition to the shaping tools it also provides some colourizing options, most notable being chromatic aberration.

### Usage Summary
1. Place the shader on a square surface like a quad MeshInstance or ColorRect and use polar coordinates.
2. Place the shader on a custom surface like the mesh in **fig.2**

> <img width="512" alt="image" src="https://github.com/user-attachments/assets/0fc3b2c2-a503-4cfc-a5a1-fa6128f1e60d" />

> <sup>fig.2 | Custom Mesh for Slash Effect </sup>

> [!NOTE]
> Regarding usage method 2, the UV on the mesh needs to be properly prepared for a "texture sweep".

Method 1 is a bit simpler and can be achieved entirely within Godot. But the slash form will be restricted. Method 2 provides you more freedom regarding the shape of the slash and is more conventional for a stylized slash effect.

## Uniforms
See sidebar for an index of all Uniforms belonging to this shader. There is around **118** of them between both variants of the shader. Good Luck.

## Uniform Descriptions
### Texture Size
vec2 | Canvas Item | 🔎`shader_parameters`
> Set this value to the size of the canvas item the shader has been applied to. This allows it to perform certain vertex transformations correctly.

### Front Cull
bool | Spatial | 🔎`shader_parameters`
> This value controls the culling of the front face.

### Back Cull
bool | Spatial | 🔎`shader_parameters`
> This value controls the culling of the back face.

## 🟦Animation Uniforms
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

## 🟦Shape Uniforms
### Mesh Wide Mask
sampler2D( suggested: Black & White Image ) | Both | 🔎`shape`
> This value masks the image produced by the shader. It is subject to minimal distortions and adjustments.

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
> This value controls the polar distortion. `.xy` controls the center position of the polarization. `.z` controls zoom and `.w` controls repetition.

### Polar Rot Deg
float | Both | 🔎`shape/adjustments`
> This value controls the rotation of the polar distortion.

### Fisheye UV
vec2 | Both | 🔎`shape/adjustments`
> This value controls the application of fisheye distortion to the shader image. The shader can interpolate between `.x` and `.y`.

### Fisheye Origin
vec4 | Both | 🔎`shape/adjustments`
> This value controls the center of the fisheye distortion when it's being applied to the shader image. The shader can interpolate between `.xy` and `.zw`.

### Fisheye UV Driver
int(enum) | Both | 🔎`shape/adjustments`
> This value controls the interpolation of `fisheye_uv` by assigning a driver.

#### Driver Table
This table is the same across most driver uniforms. When assigned a driver tells the shader to interpolate a value according to the driver spec.
| int | key | description |
| --- | --- | --- |
| 0 | **None** | Does not interpolate |
| 1 | **Time** | Interpolates with `TIME` |
| 2 | **Progress** | Interpolates with `progress` |
| 3 | **prg Ease In** | Interpolates with `progress`, Cubic Ease In |
| 4 | **prg Ease Out** | Interpolates with `progress`, Cubic Ease Out |
| 5 | **prg Ease In Out** | Interpolates with `progress`, Cubic Ease In Out |
| 6 | **prg Ease Out In** | Interpolates with `progress`, Cubic Ease Out In |
| 7-10 | **prg Custom N** | Interpolates with `progress` interpolated by a CurveTexture set in the `curves` section |

### Fisheye Origin Driver
int(enum) | Both | 🔎`shape/adjustments`
> This value controls the interpolation of `fisheye_origin` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Apply Distortion
int(bool) | Both | 🔎`shape/distortion`
> This value toggles the application of texture distortion to the shader image.

### Distort Texture
sampler2D( suggested: Black & White Noise Texture ) | Both | 🔎`shape/distortion`
> This texture is used to calculate the distortion offset. It will be sampled twice, the red channel is sampled normally and the green channel is sampled with slight transformations.

### Distort Str
float | Both | 🔎`shape/distortion`
> This value controls how much the shader image is distorted by `distort_texture`.

### Final Distort Str
float | Both | 🔎`shape/distortion`
> This value controls how much the shader image is distorted by `distort_texture`. It is only used when a driver has been assigned. This value will be interpolated to from `distort_str`.

### Scroll Distortion
vec4 | Both | 🔎`shape/distortion`
> This value scrolls `distort_texture`. The shader can interpolate between `.xy` and `.zw`.

### Scale Distortion
vec4 | Both | 🔎`shape/distortion`
> This value scales `distort_texture`. The shader can interpolate between `.xy` and `.zw`.

### Polarize Distortion
vec4 | Both | 🔎`shape/distortion`
> This value controls the polar transformation of `distort_texture`. It only works when `.w` is >= `1.0`. `.xy` controls the center position of the polarization. `.z` controls zoom and `.w` controls repetition.

### Distort Str Driver
int(enum) | Both | 🔎`shape/distortion`
> This value controls the interpolation of `distort_str` and `final_distort_str` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Distort Scroll Driver
int(enum) | Both | 🔎`shape/distortion`
> This value controls the interpolation of `scroll_distortion` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Distort Scale Driver
int(enum) | Both | 🔎`shape/distortion`
> This value controls the interpolation of `scale_distortion` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Index Shift Distortion
bool | Both | 🔎`shape/distortion`
> This value tells the shader to slightly shift the sampling of `distort_texture` by using particle ID. It exists to help differentiate particle instances of the shader.

### Base Preset
int(enum) | Both | 🔎`shape/base`
> This value selects the main shape used in the shader. The shapes are drawn using a point-based n-gon SDF.

| int | key | description |
| --- | --- | --- |
| 0 | **Custom** | Lets you define a custom shape using `custom_poly_base` |
| 1 | **bsc Triangle** | A three pointed shape |
| 2 | **plr Wedge** | A three pointed shape intended to be used with `polarize_uv` enabled |
| 3 | **crt Trinity** | Another three pointed shape, but rotated for convenience |
| 4 | **plr Rhombus** | A four pointed shape intended to be used with `polarize_uv` enabled |
| 5 | **bsc Square** | A four pointed shape |
| 6 | **plr Taper** | Another three pointed shape intended to be used with `polarize_uv` enabled |
| 7 | **bsc Diamond** | Another four pointed shape |
| 8 | **bsc Treble Star** | A three pointed star shape |
| 9 | **bsc Jax Treble Star** | A three pointed star shape with a smaller inner radius |
| 10 | **bsc Cross Star** | A four pointed star shape |
| 11 | **bsc Jax Cross Star** | A four pointed star shape with a smaller inner radius |
| 12 | **bsc Pentagram** | A five pointed star shape |
| 13 | **bsc Jax Pentagram** | A five pointed star shape with a smaller inner radius |

### Custom Poly Base
vec2[10] | Both | 🔎`shape/base`
> This value lets you define a custom shape for the shader to use when `base_preset` is set to `<0>custom`. Or modify a shape preset when `tweak_with_custom` is enabled. It should remain exactly size 10. Custom shapes can use less points but point count should be controlled with `custom_poly_base_point_count`.

### Custom Poly Base Point Count
int | Both | 🔎`shape/base`
> This value controls how many points in `custom_poly_base` are used to define a custom shape.

### Tweak With Custom
bool | Both | 🔎`shape/base`
> This value tells the shader to use the points in `custom_poly_base` to modify the current preset.

### Base Shape Size
float | Both | 🔎`shape/base`
> This value uniformly controls the size of the base shape.

### Base Rot Deg
float | Both | 🔎`shape/base`
> This value controls the rotation of the base shape.

### Base Position If
vec4 | Both | 🔎`shape/base`
> This value controls the position of the base shape. The shader can interpolate between `.xy` and `.zw`.

### Base Scale If
vec4 | Both | 🔎`shape/base`
> This value controls the scale of the base shape. The shader can interpolate between `.xy` and `.zw`.

### Base Pos Driver
int(enum) | Both | 🔎`shape/base`
> This value controls the interpolation of `base_position_if` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Base Scale Driver
int(enum) | Both | 🔎`shape/base`
> This value controls the interpolation of `base_scale_if` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Base Feather
float | Both | 🔎`shape/base_appearance`
> This value controls how soft the base shape is. A negative value will "eat away" while a positive values adds to the visual mass.

### Feather Falloff
int(enum) | Both | 🔎`shape/base_appearance`
> This value controls shaping function used to calculate feathering.

| int | key | description |
| --- | --- | --- |
| 0 | **Hermite** | Hermite interpolation via `smoothstep()` |
| 1 | **Pixiecubic** | [Double-Cubic Seat](http://www.flong.com/archive/texts/code/shapers_poly/) |
| 2 | **Exponential** | [Exponential In/Out](http://www.flong.com/archive/texts/code/shapers_exp/) |
| 3 | **Sigmoid<sup>2x</sup>** | [Double Exponential Sigmoid](http://www.flong.com/archive/texts/code/shapers_exp/) |
| 4 | **Plateauhalo** | [Double-Odd-Polynomial Seat](http://www.flong.com/archive/texts/code/shapers_poly/) |

### Feather Falloff Control
vec3 | Both | 🔎`shape/base_appearance`
> This value provides addition options for controlling the feathering calculation. Some values are unused depending on the shaping function selected.

### Base Energy
vec2 | Both | 🔎`shape/base_appearance`
> This value controls "energy" just think of it as opacity, idk why I called it that. The shader can interpolate between `.x` and `.y`.

### Base Energy Driver
int(enum) | Both | 🔎`shape/base_appearance`
> This value controls the interpolation of `base_energy` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Base Mask
sampler2D( suggested: Black & White Noise Texture ) | Both | 🔎`shape/base_mask`
> This value masks the shader image. Unlike `mesh_wide_mask` options are available to modify it further and it conforms most distortions and adjustments.

### Base Mask Control
int(enum) | Both | 🔎`shape/base_mask`
> This value controls how the mask is applied to the shader.

| int | key | description |
| --- | --- | --- |
| 0 | **Ignore** | "Static" application |
| 1 | **Step** | Mask with step, hard edge |
| 2 | **Smoothstep** | Mask with smoothstep, soft edge |

### Base Mask Pow
vec2 | Both | 🔎`shape/base_mask`
> This value is applied to `base_mask` with a `pow()` function. It controls contrast imo... but it's also like strength? The shader can interpolate between `.x` and `.y`.

### Base Mask Edge
vec4 | Both | 🔎`shape/base_mask`
> This value is used to erode the shader image using the mask and the selected control method. The shader can interpolate between `.xy` and `.zw`. Only `.x` and `.z` are used when `base_mask_control` is set to `<1>step`.

### Base Mask Scroll
vec4 | Both | 🔎`shape/base_mask`
> This value scrolls `base_mask`. The shader can interpolate between `.xy` and `.zw`.

### Base Mask Scale
vec4 | Both | 🔎`shape/base_mask`
> This value scales `base_mask`. The shader can interpolate between `.xy` and `.zw`.

### Bm Pow Driver
int(enum) | Both | 🔎`shape/base_mask`
> This value controls the interpolation of `base_mask_pow` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Bm Edge Driver
int(enum) | Both | 🔎`shape/base_mask`
> This value controls the interpolation of `base_mask_edge` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Bm Scroll Driver
int(enum) | Both | 🔎`shape/base_mask`
> This value controls the interpolation of `base_mask_scroll` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Bm Scale Driver
int(enum) | Both | 🔎`shape/base_mask`
> This value controls the interpolation of `base_mask_scale` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Index Shift Mask
bool | Both | 🔎`shape/base_mask`
> This value tells the shader to slightly shift the sampling of `base_mask` by using particle ID. It exists to help differentiate particle instances of the shader.

### Bm Auto Grad
int(enum) | Both | 🔎`shape/base_mask_autograd`
> This value applies a gradient to `base_mask`. The gradient is calculated using UV. This gradient gives it a "progression" I guess. Helpful in making certain parts of the mask erode first.

#### Autograd Table
| int | key | description |
| --- | --- | --- |
| 0 | **No** | Disables application |
| 1 | **X** | Applies a gradient along UV.x |
| 2 | **Y** | Applies a gradient along UV.y |
| 3 | **Xin** | Inversely applies a gradient along UV.x |
| 4 | **Yin** | Inversely applies a gradient along UV.y |
| 5 | **XY** | Applies a gradient along UV.xy, Diagonally from top left |
| 6 | **XYin** | Applies a gradient along UV.xy, Diagonally from bottom left |
| 7 | **XinY** | Applies a gradient along UV.xy, Diagonally from top right |
| 8 | **XinYin** | Applies a gradient along UV.xy, Diagonally from bottom right |
| 9 | **Radial** | Applies a gradient radially outward |
| 10 | **Radial Inverse** | Applies a gradient radially inward |
| 11 | **Box** | Applies a gradient radially outward, but square |
| 12 | **Box Inverse** | Applies a gradient radially inward, but square |

### Bmag Edge
vec4 | Both | 🔎`shape/base_mask_autograd`
> This value controls the edges of the autograd. This lets you "move" it per say. The shader can interpolate between `.xy` and `.zw`.

### Bmag Str
vec2 | Both | 🔎`shape/base_mask_autograd`
> This value controls the strength of the autograd. A lower values means it has less influence on `base_mask`.

### Bmag Str Driver
int(enum) | Both | 🔎`shape/base_mask_autograd`
> This value controls the interpolation of `bmag_str` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Bmag Edge Driver
int(enum) | Both | 🔎`shape/base_mask_autograd`
> This value controls the interpolation of `bmag_edge` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Base Scale Anim
int(enum) | Both | 🔎`shape/followthrough`
> This value tells the shader to automatically scale the shader image. It is convenient way to achieve a follow through / sweeping effect. The effect is dependent on a driver being assigned.

| int | key | description |
| --- | --- | --- |
| 0 | **None** | No scaling animation |
| 1 | **Xio** | Scale in and out using UV.x |
| 2 | **Xi** | Scale in UV.x |
| 3 | **Xo** | Scale out UV.x |
| 4 | **Yio** | Scale in and out using UV.y |
| 5 | **Yi** | Scale in UV.y |
| 6 | **Yo** | Scale out UV.y |

### Base Scale Anim Driver
int(enum) | Both | 🔎shape/followthrough`
> This value controls `base_scale_anim` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

## 🟦Colorize Uniforms
### Color Gradient
sampler2D ( suggested: GradientTexture1D ) | Both | 🔎`colorize`
> This value is used for colour mapping. The texture is sampled with the shader image value and used to assign a colour to that part of the image.

### Emission Intensity
float | Both | 🔎`colorize`
> This value is used for making the shader glow. It doesn't really work in 2D (Canvas Item). A value below `1.0` will darken the shader.

### Chunky Color
int | Both | 🔎`colorize`
> This value can posterize the colour mapping procedure. The effect is enabled when set greater than zero. A lower value means less colours.

### Tweak Alpha
float | Both | 🔎`colorize`
> This value controls alpha cutoff sorta. It's poorly implemented but can help if you want to remove transparent areas / harden the edge of the image.

### Shift Gradient
vec2 | Both | 🔎`colorize/tweak_gradient`
> This value shifts the sampling of `color_gradient` you'll probably have to use this or `sample_edge_pow` if it seems like the colour mapping isn't working. The shader can interpolate between `.x` and `.y`.

### Sample Edge Pow
vec3 | Both | 🔎`colorize/tweak_gradient`
> This value controls the edges of the colour map sample??? It lets you move and control how the colour mapping works with `.xy`. `.z` controls the power of the sample, so effectively it's tweaking the contrast.

### Shift Gradient Driver
int(enum) | Both | 🔎`colorize/tweak_gradient`
> This value controls the interpolation of `shift_gradient` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Gradient Bias
int(enum) | Both | 🔎`colorize/gradient_bias`
> This value applies a gradient to the colour map sample to bias the sampling. This can enable a "progression" in the sample letting certain parts with similar values be colour mapped differently

> <sup>See [Autograd Table](#autograd-table)</sup>

### Gbias Edge
vec4 | Both | 🔎`colorize/gradient_bias`
> This value controls the edge of the bias. Letting you "move" it per say. The shader can interpolate between `.xy` and `.zw`.

### Gbias Str
vec2 | Both | 🔎`colorize/gradient_bias`
> This value controls the strength of the bias. A lower value reduces the influence. The shader can interpolate between `.x` and `.y`.

### Gbias Shift
vec2 | Both | 🔎`colorize/gradient_bias`
> This value shifts the colour mapping like `shift gradient`. Literally redundant... The shader can interpolate between `.x` and `.y`.

### Gbias Rot
vec2 | Both | 🔎`colorize/gradient_bias`
> This value rotates the gradient bias before it's application. The shader can interpolate between `.x` and `.y`.

### Gb Edge Driver
int(enum) | Both | 🔎`colorize/gradient_bias`
> This value controls the interpolation of `gbias_edge` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Gb Str Driver
int(enum) | Both | 🔎`colorize/gradient_bias`
> This value controls the interpolation of `gbias_str` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Gb Shift Driver
int(enum) | Both | 🔎`colorize/gradient_bias`
> This value controls the interpolation of `gbias_shift` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Gb Rot Driver
int(enum) | Both | 🔎`colorize/gradient_bias`
> This value controls the interpolation of `gbias_rot` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Apply Chroma
int(enum) | Both | 🔎`colorize/chromatic_aberration`
> This value controls the application of a chromatic aberration effect. A `chroma_sample` greater than zero is required for the effect to be applied.

> [!WARNING]
> This effect can be heavy on performance.

| int | key | description |
| --- | --- | --- |
| 0 | **No** | Disables Chromatic Aberration |
| 1 | **Linear** | Linear splits, the conventional approach |
| 2 | **Radial** | Radial splits, the splits grow outwards |
| 3 | **Twist** | Twisted splits, the splits rotate away |

### Chroma Samples
int | Both | 🔎`colorize/chromatic_aberration`
> This value controls the number of sample used to create the chroma effect. (More samples blends smoother but heavier on performance)

### Chroma Offset
vec2 | Both | 🔎`colorize/chromatic_aberration`
> This value controls the relative distance between samples in the effect.

### Chroma Arrangement
int | Both | 🔎`colorize/chromatic_aberration`
> This value lets you alter the arrangement / colour of samples.

### Chroma Power
float | Both | 🔎`colorize/chromatic_aberration`
> This value sorta increases the saturation of the chroma effect.

### Tweak Chroma Weight
vec4 | Both | 🔎`colorize/chromatic_aberration`
> This value lets you individually tweak each channel of the chroma effect. It's shoddy at best crodie.

### Enable Proximity Fade
int(enum) | Spatial | 🔎`colorize/proximity_fade`
> This value toggles the application of proximity fade.

| int | key | description |
| --- | --- | --- |
| 0 | **No** | Disable proximity fade |
| 1 | **Normal** | Uniformly applies proximity fade |
| 2 | **Sophisticated** | Applies proximity fade non-uniformly using the shader image as a "height map" |

### Proximity Fade Distance
float | Spatial | 🔎`colorize/proximity_fade`
> This value controls the distance at which proximity fade will occur.

### Proximity Fade Offset
float | Spatial | 🔎`colorize/proximity_fade`
> This value controls the offset of proximity fade. This matters more for the `<2>sophisticated` application, but I think it influences `<1>normal` also.

## 🟦Vertex Uniforms
### Billboard
int(enum) | Spatial | 🔎`vertex`
> This value controls the shader billboard behaviour.

| int | key | description |
| --- | --- | --- |
| 0 | **No** | Disables billboarding |
| 1 | **Yes** | Enables billboarding |
| 2 | **Y** | Enables billboarding on the global Y axis |
| 3 | **Local Y** | Enables billboarding the local Y axis of the mesh |

### Camera Offset
float | Spatial | 🔎`vertex`
> This value controls the camera offset. Change it to move the mesh towards or away from the camera.

### Rescale Vertex
vec2 | Canvas Item | 🔎`vertex`
> This value resizes the canvas item.

### Mesh Offset
vec3/vec2 | Both | 🔎`vertex`
> This value offsets the position of what the shader is applied to.

### Final Mesh Offset
vec3/vec2 | Both | 🔎`vertex`
> This value offsets the position of what the shader is applied to. It is only used when a driver has been assigned. This value will be interpolated to from `Mesh Offset`.

### Mesh Offset Driver
int(enum) | Both | 🔎`vertex`
> This value controls the interpolation of `Mesh Offset` and `Final Mesh Offset` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Index Rand Mesh Rot
vec3/float | Both | 🔎`vertex`
> This value tells the shader the maximum amount to randomly rotate what the shader is applied to using particle ID.

### Maintain Irm Domain
bool | Both | 🔎`vertex`
> This value does math stuff regarding the random rotation. It's not too important and I suck at explaining what it does.

### Mesh Rotation
vec3/float | Both | 🔎`vertex`
> This value rotates what the shader is applied to in degrees.

### Animate Mesh Rotation
vec3/float | Both | 🔎`vertex`
> This value controls the velocity? at which the shader rotates what is has been applied to via `animate_mesh_rot_with`.

### Animate Mesh Rot With
int(enum) | Both | 🔎`vertex`
> This value controls what is "running" `animate_mesh_rotation`.

| int | key | description |
| --- | --- | --- |
| 0 | **Nothing** | Rotation isn't animated |
| 1 | **Time** | Rotation is animated with `TIME` |
| 2 | **Progress** | Rotation is animated with `progress` |

### Vertex Displacement Mask
sampler2D ( suggested: Black & White Image ) | Spatial | 🔎`vertex`
> This texture is used to displace the vertices of the mesh.

### Vertex Displacement Str
vec3 | Spatial | 🔎`vertex`
> This value controls how much each vertex is displaced on each axis relative to the mask.

### Final Vertex Displacement Str
vec3 | Spatial | 🔎`vertex`
> This value controls how much each vertex is displaced on each axis relative to the mask. It is only used when a driver has been assigned. This value will be interpolated to from `vertex_displacement_str`.

### Vert Disp Driver
int(enum) | Spatial | 🔎`vertex`
> This value controls the interpolation of `vertex_displacement_str` and `final_vertex_displacement_str` by assigning a driver.

> <sup>See [Driver Table](#driver-table)</sup>

### Cull Backface
bool | Canvas Item | 🔎`vertex/perspective`
> This value controls the culling of the back face.

### Fov
float | Canvas Item | 🔎`vertex/perspective`
> This value controls the FOV of the pseudo perspective. Around 90 is a good value, when you want to use it.

### Rot Y Deg
float | Canvas Item | 🔎`vertex/perspective`
> This value controls the rotation on the Y axis in pseudo perspective.

### Rot X Deg
float | Canvas Item | 🔎`vertex/perspective`
> This value controls the rotation on the X axis in pseudo perspective.

### Inset
float | Canvas Item | 🔎`vertex/perspective`
> I don't really know what this does. This implementation isn't mine.

## 🟦Curve Uniforms
### Custom A
sampler2D( suggested: CurveTexture ) | Both | 🔎`curves`
> The texture in this uniform is used for interpolation when assigned as a driver for another value. Only the red channel is used.

### Custom B
sampler2D( suggested: CurveTexture ) | Both | 🔎`curves`
> The texture in this uniform is used for interpolation when assigned as a driver for another value. Only the red channel is used.

### Custom C
sampler2D( suggested: CurveTexture ) | Both | 🔎`curves`
> The texture in this uniform is used for interpolation when assigned as a driver for another value. Only the red channel is used.

### Custom D
sampler2D( suggested: CurveTexture ) | Both | 🔎`curves`
> The texture in this uniform is used for interpolation when assigned as a driver for another value. Only the red channel is used.

## 🟦Random Uniforms
### Randomness
int(enum) | Both | 🔎'random'
> This value controls how the shader produces random values.

| int | key | description |
| --- | --- | --- |
| 0 | **BoSh** | `fract(sin(dot()))` as described in the [Book of Shaders](https://thebookofshaders.com/10/) |
| 1 | **Sinless** | `fract()` & `dot()` then `fract()`, an implementation by [Dave Hoskins](https://www.shadertoy.com/view/4djSRWp) |

### Randomness Seed
int | Both | 🔎'random'
> This value offsets the randomness.

### Index Shift Randomness
int | Both | 🔎'random'
> This value offsets the randomness using particle ID.

## 🟦Debug Uniforms
### Disable Mask
bool | Both | 🔎'debug'

### Disable Colorize
bool | Both | 🔎'debug'

### Disable Transparency
bool | Both | 🔎'debug'

### Isolate Base
int(enum) | Both | 🔎'debug'

| int | key | description |
| --- | --- | --- |
| 0 | **No** | ... |
| 1 | **Modified** | ... |
| 2 | **Basic** | ... |