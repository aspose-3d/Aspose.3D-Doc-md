---
title: Manipulate custom properties of a 3D Scene
type: docs
weight: 80
url: /java/manipulate-custom-properties-of-a-3d-scene/
description: Developers can Add, retrieve, and remove custom properties of 3D objects. RemoveProperty, GetProperty, SetProperty members of 3D objects are a set of short-handed methods to manipulate customized properties of the object.
---

## **Add, Retrieve and Remove custom properties of a 3D Object**
Developers can Add, retrieve, and remove custom properties of 3D objects. `RemoveProperty`, `GetProperty`, `SetProperty` members of 3D objects are a set of short-handed methods to manipulate customized properties of the object. This is the code example to set, retrieve and remove a custom property:

{{< highlight "java" >}}
// initialize a scene
Scene scene = new Scene();

// create a Box instance
Node box = scene.getRootNode().createChildNode("box", new Box());

// add custom property
box.setProperty("property-name", "property-value");
box.setProperty("property-name2", "property-value2");

// get a custom property by name
Property property = box.getProperties().findProperty("property-name");

// remove the custom property by name or property instance
box.removeProperty("property-name");
box.removeProperty(property);

// save 3D scene
scene.save("test.fbx", FileFormat.FBX7400ASCII);

GltfSaveOptions opt = new GltfSaveOptions(FileFormat.GLTF2);
opt.setSaveExtras(true);
scene.save("test.gltf", opt);
{{< /highlight >}}

{{% alert color="primary" %}}

`getProperty` returns the property's value, to get the `Property` instance itself use the object's `getProperties().findProperty(name)`. In order to save custom properties into the GLTF models, you need to set SaveExtras to true. The default value of SaveExtras property is false.

{{% /alert %}}
