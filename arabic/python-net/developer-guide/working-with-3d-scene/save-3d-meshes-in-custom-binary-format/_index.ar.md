---
title: وفِّر 3D شبكات بتنسيق ثنائي مخصص
type: docs
weight: 20
url: /ar/python-net/save-3d-meshes-in-custom-binary-format/
description: Using Aspose.3D for Python via .NET API, developers can open any supported 3D file, and then write meshes in the custom binary file.
---
{{% alert color="warning" %}}

**قيد حزمة Python:** تسلسل العُقد الثنائي المستخدم في هذه الميزة (`Node.accept`) غير مكشوف في حزمة Python، لذا لا يمكن تشغيل المقتطفات أدناه من Python حاليًا — راجع وثائق .NET/Java لسير العمل هذا.

{{% /alert %}}

{{% alert color="primary" %}}

باستخدام [Aspose.3D for Python via .NET API](https://products.aspose.com/3d/python-net/) ، يمكن للمطورين فتح أي ملف 3D مدعوم ، ثم كتابة الشبكات في الملف الثنائي.

{{% /alert %}}
##  **قم بتحميل ملف 3D وكتابة الشبكات في عينة برمجة ثنائية التنسيق مخصصة**
تسمح طريقة `accept` التي كشفها العضو `root_node` في فئة [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) بزيارة كل عقدة فرعية. يسمح مقتطف الرمز أدناه بتحويل الشبكات فقط.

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
