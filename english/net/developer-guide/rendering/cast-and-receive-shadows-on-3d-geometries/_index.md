---
title: Cast and Receive Shadows on 3D Geometries
type: docs
weight: 10
url: /net/cast-and-receive-shadows-on-3d-geometries/
description: Generally, some 3D file formats can store shadow related settings in geometry like FBX. Using Aspose.3D for .NET, developers can render an image by mapping shadows from the viewpoint of a light source. The image quality depends on the light source, elevation angle and distance between the camera and geometric objects.
---

{{% alert color="primary" %}}

Generally, some 3D file formats can store shadow related settings in geometry like FBX. Using [Aspose.3D for .NET](https://products.aspose.com/3d/net/), developers can render an image by mapping shadows from the viewpoint of a light source. The image quality depends on the light source, elevation angle and distance between the camera and geometric objects.

{{% /alert %}}
## **Cast and Receive Shadow**
By default, all objects in the scene cast shadows from a light source. Developers may also receive shadows on a per object basis in the object surface. This code example reveals how to set the position of light and camera objects. It also creates a plane and places three objects with different colors and shadow settings.

All geometries has `CastShadows = true` and `ReceiveShadows=true`, the shadows of red box and torus casted to the plane, the red box won't receive shadows and blue box won't cast shadows.
### **Programming Sample**
This code example casts and Receives shadows on 3D geometries.

{{< highlight "csharp" >}}
using Aspose.ThreeD.Shading;
// For complete examples and data files, please go to https://github.com/aspose-3d/Aspose.3D-for-.NET

                Scene scene = new Scene();
                Camera camera = new Camera();
                camera.NearPlane = 0.1;
                scene.RootNode.CreateChildNode("camera", camera);
                Light light;
                scene.RootNode.CreateChildNode("light", light = new Light()
                {
                    NearPlane = 0.1,
                    CastShadows = true,
                    Color = new Vector3(1, 1, 1)
                }).Transform.Translation = new Vector3(9.4785, 5, 3.18);
                light.LookAt = new Vector3(0, 0, 0);
                light.Falloff = 90;

                // Create a plane
                Node plane = scene.RootNode.CreateChildNode("plane", new Plane(20, 20));
                plane.Material = new PhongMaterial() { DiffuseColor = new Vector3(1, 0.549, 0.039) };
                plane.Transform.Translation = new Vector3(0, 0, 0);

                // Create a torus for casting shadows
                Mesh m = (new Torus("", 1, 0.4, 20, 20, Math.PI * 2)).ToMesh();
                Node torus = scene.RootNode.CreateChildNode("torus", m);
                torus.Material = new PhongMaterial() { DiffuseColor = new Vector3(1, 0.973, 0.863) };
                torus.Transform.Translation = new Vector3(2, 1, 1);

                { 
                    // Create a blue box don't cast shadows
                    m = (new Box()).ToMesh();
                    m.CastShadows = false;
                    Node box = scene.RootNode.CreateChildNode("box", m);
                    box.Material = new PhongMaterial() { DiffuseColor = new Vector3(0, 0, 1) };
                    box.Transform.Translation = new Vector3(2, 1, -1);
                }
                {
                    // Create a red box that don't receive shadow but cast shadows
                    m = (new Box()).ToMesh();
                    m.ReceiveShadows = false;
                    Node box = scene.RootNode.CreateChildNode("box", m);
                    box.Material = new PhongMaterial() { DiffuseColor = new Vector3(1, 0, 0) };
                    box.Transform.Translation = new Vector3(-2, 1, 1);
                }
                camera.ParentNode.Transform.Translation = new Vector3(10, 10, 10);
                camera.LookAt = new Vector3(0, 0, 0);
                ImageRenderOptions opt = new ImageRenderOptions() { EnableShadows = true };
                scene.Render(camera, "CastAndReceiveShadow_out.png", new Vector2(1024, 1024), "png", opt);

{{< /highlight >}}


**Render Result**

![todo:image_alt_text](cast-and-receive-shadows-on-3d-geometries_1.png)
