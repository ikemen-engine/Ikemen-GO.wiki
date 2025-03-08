> [!IMPORTANT]  
> As of this writing, everything here pertains only to the [nightly](https://github.com/ikemen-engine/Ikemen-GO/releases/tag/nightly) versions of Ikemen GO.

# Overview
Ikemen GO uses the [glTF](https://www.khronos.org/Gltf) format (in either .glb or .gltf extensions) for loading and displaying 3D assets. This format can be exported to using modelling programs such as [Blender](https://www.blender.org/).

The following glTF extensions are also supported:
* [KHR_animation_pointer](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_animation_pointer/README.md)
* [KHR_lights_punctual](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_lights_punctual/README.md)
* [KHR_materials_unlit](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_materials_unlit/README.md)
* [KHR_materials_specular](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_materials_specular/README.md)
* [KHR_texture_transform](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_texture_transform/README.md)

# Extras / custom properties
In addition to the extensions mentioned above, Ikemen GO can further tweak the rendering behavior on a per-object basis using a glTF node's "extras" field.

## trans
>Values: string of "ADD"/"SUB"/"MUL"/"NONE"  
>Default: "NONE"

Renders the object with the specified blending mode.

## id
>Values: integer
>Default: N/A

ID number used to identify a node. For use with the BGCtrl3D state controller.
This property can be applied to both nodes and animations inside a GLTF file.

## loopCount
>Values: integer
>Default: -1

Applies to animation nodes. Controls the number of times an animation will loop. -1 is treated as infinity. Note the capital C (case-sensitive)

## enabled
>Values: string
>Default: "1"

Applies to animation nodes. Controls whether the animation plays. Set this to "0" or "false" to disable.

## castShadow
>Values: integer  
>Default: 1

Toggles whether or not that object casts shadows. Set to 0 to disable.

## shadowMapBias:
>Values: float  
>Default: 0.02

[todo]

## shadowMapNear:
>Values: float  
>Default: 0.1 (point/spot lights); -20 (directional lights)

[todo]

## shadowMapFar:
>Values: float  
>Default: 50

[todo]

## shadowMapBottom:
>Values: float  
>Default: -20

[todo]

## shadowMapTop:
>Values: float  
>Default: 20

[todo]

## shadowMapLeft:
>Values: float  
>Default: -20

[todo]

## shadowMapRight:
>Values: float  
>Default: 20

[todo]

## disableZTest
>Values: boolean  
>Default: false

Disables depth testing. Not recommended unless you know exactly what you're doing.

## disableZWrite
>Values: boolean  
>Default: false

Disables writing to the depth buffer. Not recommended unless you know exactly what you're doing.

# [Model] definitions
[todo]