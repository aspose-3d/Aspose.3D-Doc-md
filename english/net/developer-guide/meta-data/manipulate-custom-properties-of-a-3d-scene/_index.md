---
title: Manipulate custom properties of a 3D Scene
type: docs
weight: 80
url: /net/manipulate-custom-properties-of-a-3d-scene/
description: Developers can Add, retrieve, and remove custom properties of 3D objects. RemoveProperty, GetProperty, SetProperty members of 3D objects are a set of short-handed methods to manipulate customized properties of the object.
---

## **Add, Retrieve and Remove custom properties of a 3D Object**
Developers can Add, retrieve, and remove custom properties of 3D objects. `RemoveProperty`, `GetProperty`, `SetProperty` members of 3D objects are a set of short-handed methods to manipulate customized properties of the object. This is the code example to set, retrieve and remove a custom property:

**C#**

{{< highlight "csharp" >}}
using Aspose.ThreeD.Formats;
// initialize a scene
Scene scene = new Scene();

// create a Box instance
var box = scene.RootNode.CreateChildNode("box", new Box());

// add custom property
box.SetProperty("property-name", "property-value");
box.SetProperty("property-name2", "property-value2");

// get a custom property by name
Property property = box.Properties.FindProperty("property-name");

// remove the custom property by name or property instance
box.RemoveProperty("property-name");
box.RemoveProperty(property);

// save 3D scene
scene.Save("test.fbx", FileFormat.FBX7400ASCII);

scene.Save("test.gltf", new GltfSaveOptions(FileFormat.GLTF2) { SaveExtras = true });
{{< /highlight >}}

{{% alert color="primary" %}}

`GetProperty` returns the property's value, to get the `Property` instance itself use the object's `Properties.FindProperty(name)`. In order to save custom properties into the GLTF models, you need to set SaveExtras to true. The default value of SaveExtras property is false.

{{% /alert %}}
