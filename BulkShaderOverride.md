<img width="640" height="144" alt="repo_header3" src="https://github.com/user-attachments/assets/2c9db923-da92-4daa-92e3-d57883d810c6" />

# 🟧BulkShaderOverride
`BulkShaderOverride.gd` is a tool script used within this repo to quickly set values on shaders with similar animation controls and uniforms. It works using setters and getters, but more importantly, this script is a **TOOL**. I wouldn't recommend using it to animate or actually setup a finished effect. You are better off writing a better script for that, or using an AnimationPlayer. Anyway here are some pointers on how to use it.

## Usage
Assign nodes to `fx_parents` to begin. The script will search the children of these nodes for shaders to modify. This script can only modify a shader if it's found in the `Material` or `MaterialOverride` property on a child node of `fx_parents`.

Once `fx_parents` is assigned. You can set the override values and press 'Push Override' to set the values on all the shaders found by the script. If you'd prefer to see changes in real time you can enable `live_updates` under 'Options'.

Use `override_progress` to scrub through the shaders. This only works when `override_derive_progress` is set to `<1>progress`. `override_time_scale` will change the speed at which the shader animates when `override_derive_progress` is set to `<0>time` and when you use any of the **playback** controls.

### Playback Controls
- **Play**: Plays the shaders once forward.
- **Reverse**: Plays the shaders once backwards.
- **Bounce**: Plays the shaders forward then backwards.
- **Showcase**: Plays the shaders forward twice, then a third time at a reduced speed.
