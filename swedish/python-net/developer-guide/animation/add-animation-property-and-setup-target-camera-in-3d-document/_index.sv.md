---
title: Lägg till animeringsegenskaper och inställningskamera i dokumentet 3D.
type: docs
weight: 10
url: /sv/python-net/add-animation-property-and-setup-target-camera-in-3d-document/
description: I Aspose.3D är objektanimation faktiskt nyckelram- animation som animerar på egenskaper. För att animera egenskaper behöver du en CurveMapping instans som kartlägger komponenter i en egenskap till olika kurvor, till exempel, en Vector3-egenskap kan ha 3 komponenter X/Y/Z, som kommer att ställa upp tre kanaler i CurveMapping, Varje kanal kan ha en uppsättning av kurvor.
---
##  **Add Animation property in 3D document**
Aspose.3D for Python via .NET stöder att visa animerad scen. Den här artikeln förklarar förutsättningarna för att flytta ett föremål.
###  **Flytta kubens position**
{{% alert color="primary" %}}

Klassobjektet [`Mesh`](https://reference.aspose.com/3d/net/aspose.threed.entities/mesh) används i koden. Vi kan [Skapa ett Mesh-klassobjekt som berättat där.](/3d/sv/net/create-and-read-an-existing-3d-scene/) och det måste animera den lokala översättningsegenskapen för noden också: [Lägga till omvandlingen i noden](/3d/sv/net/adding-transformation-to-the-node/).

{{% /alert %}}

I Aspose.3D är objektanimation faktiskt nyckelram- animation som animerar på egenskaper. För att animera egenskaper behöver du en `CurveMapping` instans som kartlägger komponenter i en egenskap till olika kurvor, t.ex. en `Vector3` egenskap kan ha 3 komponenter `X`/`Y`/`Z`, som kommer att ställa in tre kanaler i `CurveMapping`, varje kanal kan ha en uppsättning `Curve`.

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
##  **Ställ in målkameran i 3D fil**
Aspose.3D for Python via .NET erbjuder att ställa in målkameran i 3D-fil. I vissa filformat, stöder ljus/kamera mål, vilket tillåter ljuset/kameran alltid vända mot en specificerad nod, detta är användbart i animation.

{{% alert color="primary" %}}

Klasserna [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene), [`Camera`](https://reference.aspose.com/3d/net/aspose.threed.entities/camera), [`Node`](https://reference.aspose.com/3d/net/aspose.threed/node) och [`Transform`](https://reference.aspose.com/3d/net/aspose.threed/transform) används i koden. För att spara en scen används [`Scene.Save`](https://reference.aspose.com/3d/net/aspose.threed/scene/methods/save) metoden, den accepterar ett filnamn med komplett sökväg och [`FileFormat`](https://reference.aspose.com/3d/net/aspose.threed/fileformat) parameter.

{{% /alert %}}

I exempel nedan är målet och kameran inställd i 3D:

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
