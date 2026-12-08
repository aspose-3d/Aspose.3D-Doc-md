---
title: Sparen Sie 3D Maschen im benutzer definierten Binär format
type: docs
weight: 20
url: /de/python-net/save-3d-meshes-in-custom-binary-format/
description: Mit Aspose.3D for Python via .NET API können Entwickler jede unterstützte 3D-Datei öffnen und dann Netze in die benutzer definierte Binär datei schreiben.
---
{{% alert color="warning" %}}

**Einschränkung des Python-Rads:** Die von diesem Feature verwendete binäre Knoten-Serialisierung (`Node.accept`) ist im Python-Rad nicht verfügbar — die folgenden Snippets können derzeit nicht aus Python ausgeführt werden — siehe die .NET/Java-Dokumentation für diesen Workflow.

{{% /alert %}}

{{% alert color="primary" %}}

Mit [Aspose.3D for Python via .NET API](https://products.aspose.com/3d/python-net/) können Entwickler jede unterstützte 3D-Datei öffnen und dann Meshes in die Binär datei schreiben.

{{% /alert %}}
##  **Laden Sie 3D Datei und schreiben Sie Meshes in benutzer definiertes Programmier muster im Binärformat**
Die `accept`-Methode, die vom `root_node`-Mitglied in der [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene)-Klasse verfügbar ist, ermöglicht den Besuch jedes Unter knotens. Das unten stehende Code-Snippet ermöglicht nur das Konvertieren von Maschen.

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
