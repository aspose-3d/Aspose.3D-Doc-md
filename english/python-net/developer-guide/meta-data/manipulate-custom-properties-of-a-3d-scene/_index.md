---
title: Manipulate custom properties of a 3D Scene
type: docs
weight: 80
url: /python-net/manipulate-custom-properties-of-a-3d-scene/
description: Developers can Add, retrieve, and remove custom properties of 3D objects. RemoveProperty, GetProperty, SetProperty members of 3D objects are a set of short-handed methods to manipulate customized properties of the object.
---

## **Add, Retrieve and Remove custom properties of a 3D Object**
Developers can Add, retrieve, and remove custom properties of 3D objects. `RemoveProperty`, `GetProperty`, `SetProperty` members of 3D objects are a set of short-handed methods to manipulate customized properties of the object. This is the code example to set, retrieve and remove a custom property:

{{< highlight "python" >}}
from aspose.threed import Scene, FileFormat, FileContentType
from aspose.threed.entities import Box
from aspose.threed.formats import GltfSaveOptions

# initialize a scene
scene = Scene()

# create a Box instance
box = scene.root_node.create_child_node("box", Box())

# add custom property
box.set_property("property-name", "property-value")
box.set_property("property-name2", "property-value2")

# get a custom property by name
prop = box.properties.find_property("property-name")

# remove the custom property by name or property instance
box.remove_property("property-name")
box.remove_property(prop)

# save 3D scene
scene.save("test.fbx", FileFormat.FBX7400ASCII)

opt = GltfSaveOptions(FileContentType.ASCII)
opt.save_extras = True
scene.save("test.gltf", opt)
{{< /highlight >}}

{{% alert color="primary" %}}

`get_property` returns the property's value, to get the `Property` instance itself use the object's `properties.find_property(name)`. In order to save custom properties into the GLTF models, you need to set SaveExtras to true. The default value of SaveExtras property is false.

{{% /alert %}}
