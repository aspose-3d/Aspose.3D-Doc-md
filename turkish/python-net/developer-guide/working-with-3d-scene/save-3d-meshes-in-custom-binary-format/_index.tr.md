---
title: Save 3D Meshes in Custom Binary Format
type: docs
weight: 20
url: /tr/python-net/save-3d-meshes-in-custom-binary-format/
description: Aspose.3D for Python via .NET API kullanarak, geliştiriciler desteklenen herhangi bir 3D dosyasını açabilir ve daha sonra özel ikili dosyaya kafesler yazabilirler.
---
{{% alert color="warning" %}}

**Python wheel kısıtlaması:** bu özellik tarafından kullanılan ikili düğüm serileştirme (`Node.accept`) Python wheel'ında sunulmuyor, bu yüzden aşağıdaki kod parçacıkları şu anda Python'dan çalıştırılamaz — bu iş akışı için .NET/Java belgelerine bakın.

{{% /alert %}}

{{% alert color="primary" %}}

[Aspose.3D for Python via .NET API](https://products.aspose.com/3d/python-net/) kullanarak, geliştiriciler desteklenen herhangi bir 3D dosyasını açabilir ve ardından ikili dosyadaki kafesleri yazabilirler.

{{% /alert %}}
##  **3D dosyasını yükleyin ve özel ikili format programlama örneğinde kafesler yazın**
`accept` method exposed by the `root_node` member in the [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) class allows to visit each sub node. The code snippet below allows to convert meshes only.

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
