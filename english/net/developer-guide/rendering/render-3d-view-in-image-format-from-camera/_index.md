---
title: Render 3D View in Image format from Camera
type: docs
weight: 50
url: /net/render-3d-view-in-image-format-from-camera/
description: Using Aspose.3D for .NET, developers can render an image to view a realistic image of 3D model, with or without the enhanced background, textures, shadows and also adjust the image size.
---

{{% alert color="primary" %}}

Using [Aspose.3D for .NET](https://products.aspose.com/3d/net/), developers can render an image to view a realistic image of 3D model, with or without the enhanced background, textures, shadows and also adjust the image size.

{{% /alert %}}
## **Take a Picture of 3D Model from the Camera**
The `Render` method exposed by the [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) class can be used to take a picture from the active camera. Developers may also use the several different ways to navigate and position the camera in the scene. In this code example, we create a camera at position (10,10,10) in an existing 3D scene and look at the origin point for rendering.

The render options take the background color as a `Vector3` with RGB components in the 0..1 range, the output size as a `Vector2`, and the image format as a string like `"png"`:

{{< highlight "csharp" >}}
// Load scene from file
Scene scene = Scene.FromFile("camera.usdz");
// Create a camera at (10,10,10) and look at the origin point for rendering,
// It must be attached to the scene before render
Camera camera = new Camera();
scene.RootNode.CreateChildNode("camera", camera);
camera.ParentNode.Transform.Translation = new Vector3(10, 10, 10);
camera.LookAt = new Vector3(0, 0, 0);

// Specify the image render option
ImageRenderOptions opt = new ImageRenderOptions();
// Set the background color, RGB components in the 0..1 range
opt.BackgroundColor = new Vector3(0.941, 0.973, 1.0);
// Tells renderer where the it can find textures
opt.AssetDirectories.Add("textures");
// Turn on shadow
opt.EnableShadows = true;
// Render the scene in given camera's perspective into specified png file with size 1024x1024
scene.Render(camera, "Render3DModelImageFromCamera.png", new Vector2(1024, 1024), "png", opt);
{{< /highlight >}}

You can also render into an in-memory `TextureData` instead of a file, which lets you post-process or embed the rendered image without touching the disk:

{{< highlight "csharp" >}}
using Aspose.ThreeD.Render;
// Render the camera created in the previous snippet
Scene scene = new Scene();
Camera camera = new Camera();
scene.RootNode.CreateChildNode("camera", camera);
ImageRenderOptions opt = new ImageRenderOptions();
// Render into a TextureData with the R8G8B8A8 pixel format
var bitmap = new TextureData(1024, 1024, PixelFormat.R8G8B8A8);
scene.Render(camera, bitmap, opt);
{{< /highlight >}}

{{% alert color="primary" %}}

Rendering uses the Vulkan graphics API, a functioning Vulkan driver must be available on the machine where the rendering runs.

{{% /alert %}}
