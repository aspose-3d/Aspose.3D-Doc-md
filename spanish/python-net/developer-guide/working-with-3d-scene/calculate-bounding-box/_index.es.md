---
title: "Calcular un bounding box"
type: docs
weight: 30
url: /es/python-net/calculate-bounding-box/
description: "Aspose.3D for Python via .NET permite calcular el bounding box de un nodo o una entidad — la extensión alineada con los ejes que enmarca la geometría; útil para encuadrar cámaras, culling y medición de modelos."
---

# **Calcular un bounding box**

Un bounding box es la extensión alineada con los ejes que enmarca un fragmento de geometría. Aspose.3D lo calcula a partir de la geometría real de la entidad con `get_bounding_box`, expuesto tanto por las entidades como por los nodos — útil para encuadrar cámaras automáticamente, culling de vista o medir un modelo:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box

scene = Scene(Box(4.0, 6.0, 8.0).to_mesh())
node = scene.root_node.child_nodes[0]

bbox = node.get_bounding_box()
print("minimum :", bbox.minimum)
print("maximum :", bbox.maximum)
print("center  :", bbox.center)
print("size    :", bbox.size)
{{< /highlight >}}

Llamar a `get_bounding_box` en un `Node` incluye la evaluación de la transformación propia del nodo, por lo que escalar o trasladar un nodo mueve su caja en consecuencia — llamarlo en el nodo raíz de la escena da la extensión de toda la escena:

{{< highlight "python" >}}
scene_box = scene.root_node.get_bounding_box()
print("scene center:", scene_box.center, ", scene size:", scene_box.size)
{{< /highlight >}}

La estructura `BoundingBox` también expone `scale` — el mayor valor absoluto de coordenada de cualquier punto contenido — y el indicador `extent`, que informa si la caja es nula (sin geometría) o infinita.
