# Basics

Here is a quick overview of the exporter/engine's possibilities. For further detail, see dedicated sections.

## Texturing/coloring

You can use vertex paint to color your geometry, or UV textures. 

When exporting, your textures will be converted to the Playstation TIM format in 8bit mode by default. 
An option is available to use 4bits TIMs instead.

By default, the script looks for/saves textures in a 'TEX' folder in your project directory.
There is an option to use a custom folder when exporting.

## Lightsources

So far, you can use 3 directional, colored light sources. The direction, color and intensity will be used by the game engine. 
The position of the light source is irrelevant here.  
Set your light sources as "Sun" in order to get a sense of what the lighting will be in-game.

## Horizon & Ambient color

The PSX far and back color will be set according to the Blender Horizon and Ambient color parameters.

![Horizon color](https://wiki.arthus.net/assets/horizon_color.jpg)

See [this page](https://github.com/ABelliqueux/blender_io_export_psx_mesh/wiki/Light-source-values) for more details.

## Camera

You can set multiple [cameras](https://github.com/ABelliqueux/blender_io_export_psx_mesh/wiki/Camera) in your scene to use either as different camera angles you can switch between, or have the camera position interpolate between.

### Camera modes

A few different camera modes [are available.](https://github.com/ABelliqueux/blender_io_export_psx_mesh/wiki/Camera)  
![](https://wiki.arthus.net/assets/demo.gif)

## Animation

The engine supports vertex animation. You can use shape keys or use a rigging/IK setup. Just know that your animation will be converted to keyframes, i.e : Your armature won't be retained in the engine.

![](https://wiki.arthus.net/assets/vertexanim.gif)

## Rendering

There is an option to use pre-rendered backgrounds, ala Resident Evil/Parasite Eve. 

![](https://wiki.arthus.net/assets/precalc.gif)

## Flags

The exporter uses flags you'll have to set in the object's data Custom Properties tab.

![Flags](https://wiki.arthus.net/assets/flags.jpg)  

See the [dedicated sections](https://github.com/ABelliqueux/blender_io_export_psx_mesh/wiki/Flags) for a list of available flags.
