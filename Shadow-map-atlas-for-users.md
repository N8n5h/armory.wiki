# Shadow Map Atlases How-To

## Introduction

* ### Introduction to shadow maps

Like most modern game engines, Armory employs [shadow maps](https://en.wikipedia.org/wiki/Shadow_mapping) to draw shadows in a scene. This technique, simply put, it's the process of utilizing images, known as depth maps, to determine what it's lit and what is occluded when rendering the final image. This technique it's really efficient to draw shadows but it has a few different problems and limitations.

* ### Limited dynamic scenes

One of the problems with shadow maps is that it's difficult to optimize it for a considerable number of lights in a way that doesn't limit a scene by sacrificing the dynamic part of it. Relatively new and recent graphics API versions do offer tools to get around this problem, but relying on them would mean losing support for old targets and thus reducing the compatibility reach of the project considerably to solve this. Instead of doing that, another approach is using a technique called **shadow map atlasing**, which was used in combination with another one called [clustered shading](#) to solve this in a different way.

* ### What is shadow map atlasing and why it was chosen

Atlasing can be defined as the process of grouping multiple textures into one (or a few) big textures, instead of having one texture per draw call. For this case, atlasing of shadow maps refers to the process of rendering different shadow maps into the same big texture or shadow map atlas.

This approach has a few benefits. First and foremost, it solves the limitation described earlier by simply getting around it, since for the shader part the atlas is just a simple texture which can be handled normally, and second, it may save a lot of performance because the number of texture switches it's considerably reduced.

Still atlasing has a few flaws that are worth mentioning: In order to determine correctly the UV coordinates in the atlas, a few GPU cycles are wasted, and this gets amplified when dealing with point lights, which require transforming from different faces, because with atlasing you don't have wrapping textures. Lastly, it also requires implementing some kind of solution to manage the atlases, which may be complicated if you expect to keep lights and scenes dynamic.

## How-to

* ### Using shadow map atlases

Armory offers an implementation to handle shadow map atlases out-of-the-box that when enabled will automatically take care of the management of lights that affect the active scene and consequently their shadow maps, but in turn it may require taking some considerations when lighting the scene, mostly because it was expected the implementation to not restrict scenes too much by deciding for them.

> This feature it's relatively new, and because of that it is disabled by default to provide some stability for projects before it's tested enough. For now you have to opt-in in its usage, and disabling it completely removes the code related to it when compiling.

To enable it you have to activate the toggle button `Shadow Map Atlasing` that it's located under `Render Properties` > `Armory Render Path` > `Shadows`.

![how to enable the option](https://github.com/N8n5h/armory_wiki_images/blob/master/graphics/shadow-map-atlas/where-option.png "How to enable the option")

Activating it will make available a few different options to configure it to better optimize it for the needs of your project and export target, which are explained in detail below:

There are a few options worth mentioning that you have to take in mind for your scene:

* ### `Max Lights`

This sets the limit of how many visible lights will be rendered at the same time. This value is used for the uniforms related to lights, so it's to keep this in mind when targeting devices with a fairly limited amount of uniform count.

* ### `Max Lights Shadows`

This sets the limit of how many shadow maps will be rendered at the same time. The same than `Max Lights` applies to this constant.


* ###  `Shadow Map Atlas Single Map`

This feature allows choosing between a single shadow map atlas, or multiple atlases. It may save some performance since there will be just one texture, with the disadvantage that it may require a bigger atlas size to hold the same amount of lights if they were separated, but useful if you don't have many lights and want to save as much performance as possible.

* ### `Max Atlas Texture Size` - type

These values define the limits of growth for the atlases' sizes. To set this correctly, it's important to understand how the atlas is generated, its space is constructed and what to expect:

The atlas initial size will be the selected shadow map size (cascade size and cubemap size options if single map is disabled). Every time a new lights needs to be added to the atlas, it will grow by creating more tiles if the limit has not been reached yet. The way it grows it's by adding a new layer of the size of that initial size while keeping the square size. This illustrations shows how it's the growth process, assuming we picked `512` as the shadow map size:


![Illustration of how tiles are created](https://github.com/N8n5h/armory_wiki_images/blob/master/graphics/shadow-map-atlas/drawing.svg "Illustration of how tiles are created")

The max size needed at a given moment is defined by the number of visible lights at the same time in your scene, and the type of lights. The tiles needed will vary depending of the type of the light and cascades:

|                | Spot lights | Point Lights | Sun      |
|---------------:|:-----------:|:------------:|:--------:|
| tiles required |      1      |       6      | Cascades |

#### An example to make it clear:

If it's possible to see `4 point lights` at the same time, then `24 tiles` are needed. If `single map` is disabled and the `cubemap size` is `512`, it will require an atlas size of `2560x2560`. So the limit for point light atlas should be at least `4096x4096`. This is a considerable space just for 4 point lights, so to help this, `LOD` is something that is worth considering enabling depending of your scene.

If the limit is reached no more tiles will be created and lights that couldn't get in (generally because not enough tiles could be found) are simply skipped from rendering shadows until there is enough free space. It is important that you set this limit carefully, mostly because it depends on the target you will publish to GPU VRAM requirement. If the device has not enough memory for the atlas size, the game may crash or soft lock. The atlas will grow in size when needed, and will start from the minimal texture size, which is the shadow map size (cascade size and cubemap size options), so it's possible to never reach the limit depending of how you design your scene.

* #### `Shadow Map Atlas LOD (Experimental)`
This feature enables [Level Of Detail](https://en.wikipedia.org/wiki/Level_of_detail_(computer_graphics)) for shadow maps, which is an experimental feature that it's intended to save space and performance by dynamically changing the size of the required shadow map based on the distance to the camera view frustum, the closer it's, the higher the resolution, with `cascade_size` being the max size, and the min size it's computed with the `LOD subdivisions`. The highest detail is located in the near plane of the frustum (and offseted a little by the clustering algorithm) and it ends in the far plane.

### Simplified visual representation of Frustum View LOD and Culling:

![Simplified visual representation of Frustum View LOD and Culling](https://github.com/N8n5h/armory_wiki_images/blob/master/graphics/shadow-map-atlas/lod.svg)

The illustration shows a simplified visual representation of how the implementation works behind the scenes to determine the required shadow map size of a light in real time.

Notice how out of view have 0 as the size. This culling of lights is intended regardless of LOD activation. The culling depends on the calculated radius based on the strength of the lights, so a light that is just outside the view will probaby be rendered, and the bigger the strength the farther from view it has to be to be culled. This is because of how the clustering algorithm works, which is what was used to implement this type of culling.

Be aware that all lights that fall inside the view culling are rendered, even if they are completely occluded and have no visible impact in the scene, so lights that are occluded still affect performance.

At the moment there isn't much tools to debug atlasing inside of armory, but this is expected to change in future iterations of this feature. For now you can see in the debug console if a light is being rendered or not, by their status: `culled` / `visible`.

* #### `LOD Subdivisions`

This option allows controlling the number of subdivisions of LOD, for better personalization of it. The ideal configuration depends on how far the far plane distance of the camera is, and/or if there are some noticeable pops in quality because of it. Be aware that the more subdivisions the more performance it may take to handle them, because of how the algorithm to find free tiles work.