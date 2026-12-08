---
title: Hinzufügen von Animations eigenschaft und Setup-Ziel kamera in einem 3D-Dokument
type: docs
weight: 10
url: /de/python-net/add-animation-property-and-setup-target-camera-in-3d-document/
description: In Aspose.3D ist Objekt animation eigentlich eine Key-Frame-Animation, die auf Eigenschaften animiert. Um Eigenschaften zu animieren, benötigen Sie eine CurveMapping-Instanz, die Komponenten einer Eigenschaft verschiedenen Kurven zuordnet. Beispiels weise kann eine Vector3-Eigenschaft 3 Komponenten X/Y/Z enthalten, wodurch drei Kanäle in Curve Mapping eingerichtet werden. Jeder Kanal kann einen Satz haben von Kurven.
---
##  **Animation-Eigenschaft in 3D-Dokument hinzufügen**
Aspose.3D for Python via .NET unterstützt das Rendern animierter Szene. In diesem Artikel werden die Voraussetzungen zum Verschieben eines Objekts erläutert.
###  **Bewegen Sie die Position des Würfels**
{{% alert color="primary" %}}

Das [`Mesh`](https://reference.aspose.com/3d/net/aspose.threed.entities/mesh)-Klassen objekt wird im Code verwendet. Wir können [Erstellen Sie ein Mesh-Klassen objekt, wie es dort erzählt wird](/3d/de/net/create-and-read-an-existing-3d-scene/) und es muss auch die lokale Übersetzungs eigenschaft des Knotens animieren: [Hinzufügen der Transformation zum Knoten](/3d/de/net/adding-transformation-to-the-node/).

{{% /alert %}}

In Aspose.3D ist Objekt animation eigentlich eine Key-Frame-Animation, die auf Eigenschaften animiert. Um Eigenschaften zu animieren, benötigen Sie eine `CurveMapping`-Instanz, die Komponenten einer Eigenschaft verschiedenen Kurven zuordnet. Beispiels weise kann eine `Vector3`-Eigenschaft 3 Komponenten haben. `X`/`Y`/`Z`. Das wird drei Kanäle in `CurveMapping` einrichten, jeder Kanal kann einen Satz von `Curve` haben.

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.animation import BindPoint, KeyframeSequence, Interpolation
from aspose.threed.entities import Box

# Initialize scene object
scene = Scene()

# Create a cube node
mesh = Box().to_mesh()
cube1 = scene.root_node.create_child_node("cube1", mesh)

# Find translation property on node's transform object
translation = cube1.transform.find_property("Translation")

# Create a bind point based on translation property
bind_point = BindPoint(scene, translation)

# Create the animation curve on X component of the translation
keyframes = KeyframeSequence()
# Move node's translation X to 10 at 0 sec using bezier interpolation
keyframes.add(0.0, 10.0, Interpolation.BEZIER)
# Move node's translation X to 20 at 3 sec
keyframes.add(3.0, 20.0, Interpolation.BEZIER)
# Move node's translation X to 30 at 5 sec
keyframes.add(5.0, 30.0, Interpolation.LINEAR)
bind_point.bind_keyframe_sequence("X", keyframes)

# Create the animation curve on Z component of the translation
keyframes = KeyframeSequence()
# Move node's translation Z to 10 at 0 sec using bezier interpolation
keyframes.add(0.0, 10.0, Interpolation.BEZIER)
# Move node's translation Z to -10 at 3 sec
keyframes.add(3.0, -10.0, Interpolation.BEZIER)
# Move node's translation Z to 0 at 5 sec
keyframes.add(5.0, 0.0, Interpolation.LINEAR)
bind_point.bind_keyframe_sequence("Z", keyframes)

# Save 3D scene in the supported file formats
scene.save("PropertyToDocument.fbx")
{{< /highlight >}}
##  **Richten Sie die Ziel kamera in 3D-Datei ein**
Aspose.3D for Python via .NET bietet an, die Ziel kamera in 3D-Datei einzurichten. In einigen Dateiformaten unterstützt Licht/Kamera das Ziel, wodurch das Licht/die Kamera immer einem bestimmten Knoten zugewandt ist. Dies ist in der Animation nützlich.

{{% alert color="primary" %}}

Die Klassen [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene), [`Camera`](https://reference.aspose.com/3d/net/aspose.threed.entities/camera), [`Node`](https://reference.aspose.com/3d/net/aspose.threed/node) und [`Transform`](https://reference.aspose.com/3d/net/aspose.threed/transform) werden im Code verwendet. Um eine Szene zu speichern, wird die [`Scene.Save`](https://reference.aspose.com/3d/net/aspose.threed/scene/methods/save)-Methode verwendet. Sie akzeptiert einen Dateinamen mit vollständigem Pfad und [`FileFormat`](https://reference.aspose.com/3d/net/aspose.threed/fileformat)-Parameter.

{{% /alert %}}

Im folgenden Beispiel wird das Ziel und die Kamera in der 3D-Datei eingerichtet:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Camera
from aspose.threed.utilities import Vector3

# Initialize scene object
scene = Scene()
# Get a child node object
camera = Camera()
camera_node = scene.root_node.create_child_node("camera", camera)
# Set camera node translation
camera_node.transform.translation = Vector3(100.0, 20.0, 0.0)
# Setup the target the camera always looks at
camera.target = scene.root_node.create_child_node("target")
# Save the scene
scene.save("camera-test.3ds")
{{< /highlight >}}
