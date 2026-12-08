---
title: Enregistrer une scène 3D dans le PDF
type: docs
weight: 60
url: /fr/python-net/save-a-3d-scene-in-the-pdf/
description: La classe Scene de Aspose.3D API représente une scène 3D. Les développeurs peuvent construire une scène 3D en ajoutant Caméra, Lumière, polygones et diverses autres entités. Ils peuvent également enregistrer une scène 3D au format PDF.
---
{{% alert color="primary" %}} 

La classe [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) de la scène Aspose.3D API représente une scène 3D. Les développeurs peuvent construire une scène 3D en ajoutant Caméra, Lumière, polygones et diverses autres entités. Ils peuvent également enregistrer une scène 3D dans le format de fichier PDF.

{{% /alert %}} {{% alert color="primary" %}} 

Aspose.3D for Python via .NET écrit directement les informations sur API et le numéro de version dans les documents de sortie. Par exemple, lors du rendu d'un dessin à PDF, Aspose.3D for Python via .NET remplit le champ `Application` avec la valeur 'Aspose. Champ 3D' et `PDF Producer` avec la valeur, e.g 'Aspose.3D 17.9'.

Veuillez noter que vous ne pouvez pas demander à Aspose. Diagramme pour Python via .NET API de modifier ou de supprimer ces informations de la sortie Documents.

{{% /alert %}} 
##  **Créer un 3D PDF avec un cylindre, et rendu en mode illustration ombré avec CAD éclairage optimisé**
La méthode Save de la classe `Scene` permet de sauvegarder une scène 3D au format PDF. Les développeurs peuvent charger n'importe quel fichier pris en charge 3D ou créer une nouvelle scène 3D, ils peuvent enregistrer une scène 3D au format PDF comme indiqué dans cet exemple de code:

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
