<img width="1280" height="144" alt="repo_header2" src="https://github.com/user-attachments/assets/a74518d8-f7da-4754-b855-7fee6115be65" />

# Procedural Idyllic Slash 
- ✅ Spatial
- ✅ Canvas Item

> ![psi_cosmic](https://github.com/user-attachments/assets/5efa2eee-7705-41c3-99f4-f88ff002e135)

> <sup>fig.1 | Cosmic Slash 3D</sup>

## Usage Summary
This shader was designed to make slash effects. This can be done in two ways.
1. Place the shader on a square surface like a quad mesh instance or ColorRect and use polar coordinates.
2. Place the shader on a custom surface like the mesh in **fig.2**

> <img width="512" alt="image" src="https://github.com/user-attachments/assets/0fc3b2c2-a503-4cfc-a5a1-fa6128f1e60d" />

> <sup>fig.2 | Custom Mesh for Slash Effect </sup>

> [!NOTE]
> Regarding usage method 2, the UV on the mesh needs to be properly prepared.

Method 1 is a bit simpler can be achieved entirely within Godot but the slash form will be restricted. Method 2 provides you more freedom regarding the shape of the slash and is more conventional for a stylized slash effect.

## Uniforms

| expected type | uniform name | availability |
| --- | --- | --- |
| vec2 | Texture Size | Canvas Item |
| float | Progress | Both | 
| int(enum) | Derive Progress | Both |
| int(enum) | Ease Progress | Both |
| sampler2D(CurveTexture) | Custom Ease | Both |
| float | Time Scale | Both |
| sampler2D(Texture) | Mesh Wide Mask | Both |
| int(enum) | Apply Mwm | Both |
| float | Final Base Pow | Both |
| int(enum) | Polarize UV | Both |
| vec4 | Polarize Settings | Both |

## Uniform Descriptions