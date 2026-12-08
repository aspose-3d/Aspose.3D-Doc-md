---
title: Risparmia 3D mesh in formato binario personalizzato
type: docs
weight: 20
url: /it/python-net/save-3d-meshes-in-custom-binary-format/
description: Utilizzando Aspose.3D for Python via .NET API, gli sviluppatori possono aprire qualsiasi file 3D supportato e quindi scrivere mesh nel file binario personalizzato.
---
{{% alert color="warning" %}}

**Limitazione della wheel Python:** la serializzazione binaria dei nodi usata da questa funzionalità (`Node.accept`) non è esposta nella wheel Python — gli snippet seguenti non possono quindi essere eseguiti da Python al momento — vedere la documentazione .NET/Java per questo flusso di lavoro.

{{% /alert %}}

{{% alert color="primary" %}}

Utilizzando [Aspose.3D for Python via .NET API](https://products.aspose.com/3d/python-net/), gli sviluppatori possono aprire qualsiasi file 3D supportato e quindi scrivere mesh nel file binario.

{{% /alert %}}
##  **Carica 3D file e scrivi mesh in formato binario personalizzato campione di programmazione**
Il metodo `accept` esposto dal membro `root_node` nella classe [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) consente di visitare ogni sottododo. Lo snippet di codice di seguito consente di convertire solo le mesh.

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
