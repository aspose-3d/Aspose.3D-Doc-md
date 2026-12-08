---
title: Spara en 3D i PDF
type: docs
weight: 60
url: /sv/python-net/save-a-3d-scene-in-the-pdf/
description: Scenklassen för Aspose.3D API representerar en 3D scen. Utvecklare kan bygga en 3D scen genom att lägga till Kamera, Ljus, polygoner och olika andra enheter. De kan nu också spara en 3D-scen i PDF-formatet.
---
{{% alert color="primary" %}} 

Klassen [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) för Aspose.3D API representerar en 3D scen. Utvecklare kan bygga en 3D scen genom att lägga till Kamera, Ljus, polygoner och olika andra enheter. De kan nu också spara en 3D-scen i PDF-formatet.

{{% /alert %}} {{% alert color="primary" %}} 

Aspose.3D for Python via .NET skriver direkt informationen om API och versionsnummer i utdatadokumenten. Till exempel, när en ritning görs med PDF, fyller Aspose.3D for Python via .NET fältet `Application` med värde 'Aspose. 3D och `PDF Producer` fält med värde, e. 'Aspose. 3D 17,9'.

Observera att du inte kan instruera Aspose. Diagram för Python via .NET API för att ändra eller ta bort denna information från utdatadokument.

{{% /alert %}} 
##  **Skapa en 3D PDF med en cylinder, och renterad i skuggat illustrationsläge med CAD Optimerad belysning**
Metoden Spara i `Scene`-klassen gör det möjligt att spara en 3D-scen i PDF-formatet. Utvecklare kan ladda en 3D-fil som stöds eller bygga en ny 3D-scen, de kan spara en 3D scen i PDF-formatet som visas i det här kodexemplet:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Cylinder
from aspose.threed.formats import PdfLightingScheme, PdfRenderMode, PdfSaveOptions
from aspose.threed.shading import PhongMaterial
from aspose.threed.utilities import Vector3

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Create a new scene
scene = Scene()
material = PhongMaterial()
material.diffuse_color = Vector3(0.0, 0.545, 0.545)
#  Create a cylinder child node
scene.root_node.create_child_node("cylinder", Cylinder()).material = material
#  Set rendering mode and lighting scheme
opt = PdfSaveOptions()
opt.lighting_scheme = PdfLightingScheme.CAD
opt.render_mode = PdfRenderMode.SHADED_ILLUSTRATION
#  Save in the PDF format
scene.save("output.pdf", opt)
{{< /highlight >}}
