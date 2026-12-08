---
title: "Calcolare un bounding box"
type: docs
weight: 30
url: /it/python-net/calculate-bounding-box/
description: "Aspose.3D for Python via .NET consente di calcolare il bounding box di un nodo o di un'entità — l'estensione allineata agli assi che incornicia la geometria; utile per inquadrare le camere, il culling e la misurazione dei modelli."
---

# **Calcolare un bounding box**

Un bounding box è l'estensione allineata agli assi che incornicia un pezzo di geometria. Aspose.3D lo calcola dalla geometria reale dell'entità con `get_bounding_box`, esposto sia dalle entità che dai nodi — utile per inquadrare automaticamente le camere, il culling della vista o misurare un modello:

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

La chiamata di `get_bounding_box` su un `Node` include la valutazione della trasformazione propria del nodo, quindi scalare o traslare un nodo sposta di conseguenza il suo box — chiamarla sul nodo radice della scena fornisce l'estensione dell'intera scena:

{{< highlight "python" >}}
scene_box = scene.root_node.get_bounding_box()
print("scene center:", scene_box.center, ", scene size:", scene_box.size)
{{< /highlight >}}

La struttura `BoundingBox` espone anche `scale` — il più grande valore assoluto di coordinata tra i punti contenuti — e il flag `extent`, che riporta se il box è nullo (nessuna geometria) o infinito.
