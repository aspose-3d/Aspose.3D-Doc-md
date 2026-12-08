---
title: Triangulación de un polígono simple
type: docs
weight: 30
url: /es/python-net/triangulation-of-a-simple-polygon/
description: Usando Aspose.3D for Python via .NET API, los desarrolladores pueden triangular un polígono simple. Cualquier polígono se puede dividir en triángulos. Todas las operaciones y cálculos para triángulos se pueden aplicar por partes al polígono.
---
{{% alert color="primary" %}}

Usando [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API, los desarrolladores pueden triangular un polígono simple. Cualquier polígono se puede dividir en triángulos. Todas las operaciones y cálculos para triángulos se pueden aplicar por partes al polígono.

{{% /alert %}}
##  **Triangulando un polígono**
Los desarrolladores pueden elegir vértices de un área de polígono y luego formar triángulos llamando al método Triangulate de la clase [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier), cada uno de los formularios V{1}, V{i-1}, V{i} con el índice i yendo de 3 a n. Las clases `Vertex` y `PolygonCanvas` en el archivo `Triangulate/PolygonCanvas.py` bajo la aplicación demo (nombre: Triangulate) demuestra la forma de triangular un polígono usando Aspose.3D API.

{{% alert color="primary" %}}

Hemos preparado un proyecto de demostración. Por favor refiérase a [Esta URL](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/Demos).

{{% /alert %}}
###  **Muestra de programación para triangulación**
En este ejemplo de código se seleccionan vértices de un área de polígono y, a continuación, se aplica un algoritmo para crear triángulos. Puede descargar el proyecto de trabajo completo de este ejemplo desde [Aquí](https://github.com/aspose-3d/Aspose.3D-for-.NET/).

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
