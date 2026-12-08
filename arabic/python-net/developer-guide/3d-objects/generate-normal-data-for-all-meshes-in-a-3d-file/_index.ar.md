---
title: إنشاء بيانات عادية لجميع الشبكات في ملف 3D
type: docs
weight: 70
url: /ar/python-net/generate-normal-data-for-all-meshes-in-a-3d-file/
description: باستخدام Aspose.3D for Python via .NET ، يمكن للمطورين إنشاء بيانات عادية لجميع الشبكات في أي طراز 3D (بدون البيانات العادية).
---
{{% alert color="primary" %}}

باستخدام [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) ، يمكن للمطورين إنشاء بيانات عادية لجميع الشبكات في أي طراز 3D (بدون البيانات العادية).

{{% /alert %}}
##  **إنشاء بيانات عادية لجميع الشبكات في ملف 3DS**
يمكن استخدام طريقة `generate_normal` التي تعرضها فئة [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) لإنشاء بيانات عادية لجميع الشبكات في ملف 3DS. إذا تم تحديد عنصر `VertexElementSmoothingGroup` في الشبكة ، فسيتم تنعيم البيانات العادية التي تم إنشاؤها بواسطة `VertexElementSmoothingGroup`.
###  **Pروغرامينغ ple وافرة**
يقوم مثال الرمز هذا بتحميل ملف 3DS ، وزيارة جميع العقد وإنشاء بيانات عادية لجميع الشبكات.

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
