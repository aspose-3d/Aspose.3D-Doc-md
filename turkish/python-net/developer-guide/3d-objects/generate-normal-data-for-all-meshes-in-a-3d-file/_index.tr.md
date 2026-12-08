---
title: 3D dosyasında tüm ağlar için normal veri oluştur
type: docs
weight: 70
url: /tr/python-net/generate-normal-data-for-all-meshes-in-a-3d-file/
description: Aspose.3D for Python via .NET kullanarak, geliştiriciler herhangi bir 3D modelinde (normal veri olmadan) tüm ağlar için normal veri oluşturabilirler.
---
{{% alert color="primary" %}}

[Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) kullanarak, geliştiriciler herhangi bir 3D modelinde (normal veri olmadan) tüm ağlar için normal veri oluşturabilirler.

{{% /alert %}}
##  **3DS dosyasında tüm ağlar için normal veri oluştur**
[`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) sınıfı tarafından maruz kalan `generate_normal` yöntemi, 3DS dosyasındaki tüm ağlar için normal veri oluşturmak için kullanılabilir. Eğer `VertexElementSmoothingGroup` elemanı örgüde tanımlanmışsa, oluşturulan normal veriler `VertexElementSmoothingGroup` tarafından düzeltilecektir.
###  **Programming ample ample**
Bu kod örneği 3DS dosyasını yükler, tüm düğümleri ziyaret eder ve tüm ağlar için normal veri oluşturur.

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
