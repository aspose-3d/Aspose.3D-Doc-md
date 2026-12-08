---
title: "Berechnung einer Bounding-Box"
type: docs
weight: 30
url: /de/python-net/calculate-bounding-box/
description: "Aspose.3D for Python via .NET ermöglicht die Berechnung der Bounding-Box eines Knotens oder einer Entität – die achsenparallele Ausdehnung, die die Geometrie umschließt; nützlich für Kameraausrichtung, Culling und Vermessung von Modellen."
---

# **Berechnung einer Bounding-Box**

Eine Bounding-Box ist die achsenparallele Ausdehnung, die ein Stück Geometrie umschließt. Aspose.3D berechnet sie aus der echten Geometrie der Entität mittels `get_bounding_box`, das sowohl von Entitäten als auch von Knoten bereitgestellt wird — praktisch für automatisches Kamera-Framing, View-Culling oder die Vermessung eines Modells:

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

Der Aufruf von `get_bounding_box` auf einem `Node` bezieht die Auswertung der eigenen Transformation des Knotens ein: Skalieren oder Verschieben eines Knotens verschiebt daher seine Box entsprechend — der Aufruf auf dem Wurzelknoten der Szene liefert die Ausdehnung der gesamten Szene:

{{< highlight "python" >}}
scene_box = scene.root_node.get_bounding_box()
print("scene center:", scene_box.center, ", scene size:", scene_box.size)
{{< /highlight >}}

Die Struktur `BoundingBox` stellt auch `scale` bereit — den absolut größten Koordinatenwert eines enthaltenen Punktes — und das Flag `extent`, das angibt, ob die Box null (keine Geometrie) oder unendlich ist.
