---
title: Генерировать нормальные данные для всех ячеек в файле 3D
type: docs
weight: 70
url: /ru/python-net/generate-normal-data-for-all-meshes-in-a-3d-file/
description: Используя Aspose.3D for Python via .NET, разработчики могут генерировать нормальные данные для всех ячеек в любой модели 3D (без нормальных данных).
---
{{% alert color="primary" %}}

Используя [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), разработчики могут генерировать нормальные данные для всех ячеек в любой модели 3D (без нормальных данных).

{{% /alert %}}
##  **Генерировать нормальные данные для всех ячеек в файле 3DS**
Метод `generate_normal`, представленный классом [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier), можно использовать для генерации нормальных данных для всех ячеек в файле 3DS. Если элемент `VertexElementSmoothingGroup` был определен в сетке, сгенерированные нормальные данные будут сглажены на `VertexElementSmoothingGroup`.
###  **Образец программирования**
Этот пример кода загружает файл 3DS, посещает все узлы и создает нормальные данные для всех ячеек.

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Mesh, PolygonModifier, VertexElementNormal

# Load a 3ds file, 3ds file doesn't have normal data, but it has smoothing group
s = Scene.from_file("camera.3ds")

def generate_normals(node):
    mesh = node.entity
    if isinstance(mesh, Mesh):
        normals = PolygonModifier.generate_normal(mesh)
        mesh.vertex_elements.add(normals)
    for child in node.child_nodes:
        generate_normals(child)

generate_normals(s.root_node)
{{< /highlight >}}
