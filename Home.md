# Getting Started

## Environment

Having checked out the repository, the fastest way of building and running one of the sample applications is to open the Visual Studio solution file in Visual Studio 2017 and select a configuration depending on your desired rendering api. The Visual Studio `.sln` file is located at `visual_studio\cg_base.sln`. 

There are several build configurations which can be chosen from:
* `Release_GL46`
* `Debug_GL46`
* `Debug_GL46_LinkReleaseLibs`
* `Release_Vulkan`
* `Debug_Vulkan`
* `Debug_Vulkan_LinkReleaseLibs`
* `Release_GLES32`
* `Debug_GLES32`
* `Debug_GLES32_LinkReleaseLibs`

Each configuration represents a specific rendering API, three of which are planned to be supported, namely:
* OpenGL 4.6 core profile, utilizing GLFW for window creation and context management
* Vulkan, also utilizing GLFW
* OpenGL ES 3.2 in order to build for and deploy to Android

The suffixes `_LinkReleaseLibs` mean, that that specific build configuration links the external release libraries to a debug build of `cg_base`. This speeds up things like model loading and image loading at run-time but still leaves debug functionality for `cg_base` intact.

## Basic program structure

Selecting a specific build configuration will result in a different type of context being returned by the `cgb::context()` function. A context contains all functionality specific to a certain rendering API. E.g. if you call `cgb::context().create_texture(...)` and you navigate to the definition of the `create_texture`-method, you'll see for both, OpenGL 4.6 and OpenGL ES 3.2, a call to `glGenTextures`, whereas for the Vulkan context, you'll probably see a call to `vkMapMemory` and the utilization of a `VkImageCreateInfo` struct.

A context will initialize itself, so in your main-function you can just start using it right away. You'll typically want to start by creating a window:

```
auto mainWnd = cgb::context().create_window();
```

Using the `cgb::composition` class, a game- or rendering-loop can be started using a window and multiple "updateable" or "renderable" objects. The requirement for these objects is to derive from `cgb::cg_object`. The loop for a composition can be started using the following code:

```
auto hello = cgb::composition<cgb::fixed_update_timer>({
	&mainWnd // pass the window
}, {
	my_first_cg_object // pass one or multiple objects to update and render
});
hello.start();
```