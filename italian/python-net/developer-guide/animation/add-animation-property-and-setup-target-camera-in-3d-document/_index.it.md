---
title: Aggiungi proprietà di animazione e configurazione della fotocamera di destinazione nel documento 3D
type: docs
weight: 10
url: /it/python-net/add-animation-property-and-setup-target-camera-in-3d-document/
description: In Aspose.3D, l'animazione dell'oggetto è in realtà un'animazione con fotogrammi chiave che anima le proprietà. Per animare le proprietà, è necessaria un'istanza CurveMapping che mappa i componenti di una proprietà a curve diverse, ad esempio, una proprietà Vector3 può avere 3 componenti X/Y/Z, che imposteranno tre canali in CurveMapping, ogni canale può avere un insieme di curve.
---
##  **Aggiungi proprietà Animazione nel documento 3D**
Aspose.3D for Python via .NET supporta il rendering della scena animata. Questo articolo spiega i prerequisiti per spostare un oggetto.
###  **Sposta la posizione del cubo**
{{% alert color="primary" %}}

L'oggetto della classe [`Mesh`](https://reference.aspose.com/3d/net/aspose.threed.entities/mesh) viene utilizzato nel codice. Possiamo [Creare un oggetto classe Mesh come narrato lì](/3d/it/net/create-and-read-an-existing-3d-scene/) ed è necessario animare anche la proprietà di traduzione locale del nodo: [Aggiunta della trasformazione al nodo](/3d/it/net/adding-transformation-to-the-node/).

{{% /alert %}}

In Aspose.3D, l'animazione dell'oggetto è in realtà un'animazione con fotogrammi chiave che anima le proprietà. Per animare le proprietà, hai bisogno di un'istanza `CurveMapping` che mappa i componenti di una proprietà a curve diverse, ad esempio, una proprietà `Vector3` può avere 3 componenti `X`/`Y`/`Z`, che imposterà tre canali in `CurveMapping`, ogni canale può avere un set di `Curve`.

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
##  **Configurazione della fotocamera di destinazione nel file 3D**
Aspose.3D for Python via .NET offre la configurazione della fotocamera di destinazione nel file 3D. In alcuni formati di file, la luce/la fotocamera supporta il target, che consente alla luce/fotocamera di affrontare sempre un nodo specificato, questo è utile nell'animazione.

{{% alert color="primary" %}}

Le classi [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene), [`Camera`](https://reference.aspose.com/3d/net/aspose.threed.entities/camera), [`Node`](https://reference.aspose.com/3d/net/aspose.threed/node) e [`Transform`](https://reference.aspose.com/3d/net/aspose.threed/transform) vengono utilizzate nel codice. Per salvare una scena, viene utilizzato il metodo [`Scene.Save`](https://reference.aspose.com/3d/net/aspose.threed/scene/methods/save), accetta un nome file con percorso completo e un parametro [`FileFormat`](https://reference.aspose.com/3d/net/aspose.threed/fileformat).

{{% /alert %}}

Nell'esempio seguente, la destinazione e la fotocamera sono configurate nel file 3D:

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
