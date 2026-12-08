---
title: Agregar la propiedad Animation y configurar la cámara de destino en el documento 3D
type: docs
weight: 10
url: /es/python-net/add-animation-property-and-setup-target-camera-in-3d-document/
description: En Aspose.3D, la animación de objetos es en realidad una animación de fotogramas clave que se anima en las propiedades. Para animar las propiedades, necesita una instancia de CurveMapping que asigne los componentes de una propiedad a diferentes curvas, por ejemplo, una propiedad Vector3 puede tener 3 componentes X/Y/Z, que configurará tres canales en CurveMapping, cada canal puede tener un conjunto de curvas.
---
##  **Agregar la propiedad Animation en el documento 3D**
Aspose.3D for Python via .NET admite la representación de escenas animadas. En este artículo se explican los requisitos previos para mover un objeto.
###  **Mover la posición del cubo**
{{% alert color="primary" %}}

El objeto de clase [`Mesh`](https://reference.aspose.com/3d/net/aspose.threed.entities/mesh) se está utilizando en el código. Podemos [Crear un objeto de clase Mesh como se narra allí](/3d/es/net/create-and-read-an-existing-3d-scene/) y también debe animar la propiedad de traducción local del nodo: [Adición de la transformación al nodo](/3d/es/net/adding-transformation-to-the-node/).

{{% /alert %}}

En Aspose.3D, la animación de objetos es en realidad una animación de fotogramas clave que se anima en las propiedades. Para animar propiedades, necesita una instancia `CurveMapping` que asigne componentes de una propiedad a diferentes curvas, por ejemplo, una propiedad `Vector3` puede tener 3 componentes `X`/`Y`/`Z`, que configurará tres canales en `CurveMapping`, cada canal puede tener un conjunto de `Curve`.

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
##  **Configurar la cámara de destino en el archivo 3D**
Aspose.3D for Python via .NET ofrece configurar la cámara de destino en el archivo 3D. En algunos formatos de archivo, light/camera admite target, lo que permite que la luz/cámara siempre se enfrente a un nodo específico, esto es útil en animación.

{{% alert color="primary" %}}

Las clases [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene), [`Camera`](https://reference.aspose.com/3d/net/aspose.threed.entities/camera), [`Node`](https://reference.aspose.com/3d/net/aspose.threed/node) y [`Transform`](https://reference.aspose.com/3d/net/aspose.threed/transform) están siendo utilizadas en el código. Para guardar un método Scene, se está utilizando el método [`Scene.Save`](https://reference.aspose.com/3d/net/aspose.threed/scene/methods/save), acepta un nombre de archivo con la ruta completa y el parámetro [`FileFormat`](https://reference.aspose.com/3d/net/aspose.threed/fileformat).

{{% /alert %}}

En el siguiente ejemplo, el objetivo y la cámara se configuran en el archivo 3D:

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
