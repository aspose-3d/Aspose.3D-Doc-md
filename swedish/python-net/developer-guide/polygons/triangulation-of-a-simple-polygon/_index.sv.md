---
title: Triangulering av en enkel polygon
type: docs
weight: 30
url: /sv/python-net/triangulation-of-a-simple-polygon/
description: Med Aspose.3D for Python via .NET API kan utvecklare triangulera en enkel polygon. Alla polygon kan delas upp i trianglar. Alla åtgärder och beräkningar för trianglar kan delvis appliceras på polygonen.
---
{{% alert color="primary" %}}

Med [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API kan utvecklare triangulera en enkel polygon. Alla polygon kan delas upp i trianglar. Alla åtgärder och beräkningar för trianglar kan delvis appliceras på polygonen.

{{% /alert %}}
##  **Triangulera en polygon**
Utvecklare kan välja hörn från ett polygonområde och därefter bilda trianglar genom att kalla Triangulate-metoden för klassen [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier), Var och en av blanketten V{1}, V{i-1}, V{i} med indexet i från 3 till n. `Vertex` och `PolygonCanvas` klasser i `Triangulate/PolygonCanvas.py`- filen under demoprogrammet (namn: Triangulate) visar sättet att triangulera en polygon med Aspose. 3D API.

{{% alert color="primary" %}}

Vi har förberett ett demoprojekt. Se [Webbadressen](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/Demos).

{{% /alert %}}
###  **Programmeringsprov för triangulering**
Detta kodexempel plockar hörn från ett polygonområde, och använder sedan en algoritm för att skapa trianglar. Du kan ladda ner komplett arbetsprojekt med detta exempel från [Här](https://github.com/aspose-3d/Aspose.3D-for-.NET/).

{{< highlight "python" >}}
from aspose.threed.entities import PolygonModifier
from aspose.threed.utilities import Vector4

# Create the vertices of a simple polygon, a square with a notch
polygon = [
    Vector4(0.0, 0.0, 0.0),
    Vector4(4.0, 0.0, 0.0),
    Vector4(4.0, 1.0, 0.0),
    Vector4(2.0, 1.0, 0.0),
    Vector4(2.0, 2.0, 0.0),
    Vector4(0.0, 2.0, 0.0),
]
# Triangulate the polygon into triangles
triangles = PolygonModifier.triangulate(polygon)
print("The polygon is triangulated into {} triangles".format(len(triangles)))
{{< /highlight >}}
