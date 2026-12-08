---
title: Spara 3D i egna binärformat
type: docs
weight: 20
url: /sv/python-net/save-3d-meshes-in-custom-binary-format/
description: Using Aspose.3D for Python via .NET API, developers can open any supported 3D file, and then write meshes in the custom binary file.
---
{{% alert color="warning" %}}

**Begränsning i Python-hjulet:** den binära nodserialisering som denna funktion använder (`Node.accept`) exponeras inte i Python-hjulet, så kodexemplerna nedan kan för närvarande inte köras från Python – se .NET/Java-dokumentationen för detta arbetsflöde.

{{% /alert %}}

{{% alert color="primary" %}}

Med [Aspose.3D for Python via .NET API](https://products.aspose.com/3d/python-net/) kan utvecklare öppna vilken 3D-fil som stöds och sedan skriva maskor i binärfilen.

{{% /alert %}}
##  **Ladda 3D Arkiv och skriva meshes i egna binärformatprogrammeringsprov.**
`accept`-metoden exponerad av `root_node`-medlemmen i [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene)-klassen tillåter att besöka varje delnod. Kodsnippet nedan tillåter att endast konvertera maskor.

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
