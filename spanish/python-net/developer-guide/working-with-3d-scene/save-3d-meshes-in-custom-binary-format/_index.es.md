---
title: Guardar mallas 3D en formato binario personalizado
type: docs
weight: 20
url: /es/python-net/save-3d-meshes-in-custom-binary-format/
description: Utilizando Aspose.3D for Python via .NET API, los desarrolladores pueden abrir cualquier archivo 3D compatible y, a continuación, escribir mallas en el archivo binario personalizado.
---
{{% alert color="warning" %}}

**Limitación de la rueda de Python:** la serialización binaria de nodos usada por esta característica (`Node.accept`) no está expuesta en la rueda de Python, por lo que los fragmentos siguientes no pueden ejecutarse desde Python por el momento — vea la documentación de .NET/Java para este flujo de trabajo.

{{% /alert %}}

{{% alert color="primary" %}}

Usando [Aspose.3D for Python via .NET API](https://products.aspose.com/3d/python-net/), los desarrolladores pueden abrir cualquier archivo 3D compatible y luego escribir mallas en el archivo binario.

{{% /alert %}}
##  **Cargar mallas de archivo y escritura 3D en muestra de programación de formato binario personalizado**
El método `accept` expuesto por el miembro `root_node` en la clase [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) permite visitar cada sub nodo. El fragmento de código a continuación solo permite convertir mallas.

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box
from aspose.threed.utilities import Vector3

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Load a 3D file into Aspose.3D
scene = Scene.from_file("document.fbx")
box = scene.root_node.create_child_node("box", Box())
box.transform.scaling = Vector3(12.0, 12.0, 12.0)
box.transform.translation = Vector3(10.0, 0.0, 0.0)
#  Serialize the node into binary file
with open("out" + "customData", "wb") as output:
    scene.root_node.accept(output, "3d")
{{< /highlight >}}
