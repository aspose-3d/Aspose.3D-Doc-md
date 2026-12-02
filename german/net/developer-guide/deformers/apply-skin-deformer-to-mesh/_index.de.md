---
title: Einen Skin-Deformer auf ein Mesh anwenden
type: docs
weight: 10
url: /de/net/apply-skin-deformer-to-mesh/
description: "Aspose.3D for .NET ermöglicht die Bindung eines Meshes an ein Skelett mit einem SkinDeformer — jeder Knochen steuert über Blendgewichte eine Teilmenge der Kontrollpunkte des Meshes und ermöglicht so Skelettanimation."
---

# **Einen Skin-Deformer auf ein Mesh anwenden**
Skelettanimation funktioniert, indem ein Mesh an ein Skelett gebunden wird: Ein `SkinDeformer` verbindet die Kontrollpunkte des Meshes mit einem oder mehreren Knochen, und das Bewegen der Knochenknoten verschiebt die Teile des Meshes, die sie beeinflussen.

Jeder `Bone` im Deformer ist über seine Eigenschaft `Node` mit einem `Node` der Szene — dem Knochenknoten — verknüpft. Jeder Kontrollpunkt der Geometrie kann an mehr als einen Knochen gebunden sein; die Blendgewichte pro Kontrollpunkt definieren, wie stark jeder Knochen diesen Punkt beeinflusst.

# **Ein geskinntes Mesh erstellen**
Dieses Codebeispiel erstellt ein langes Box-Mesh, baut ein Zweiknochen-Skelett auf und bindet die untere Hälfte des Meshes an den ersten und die obere Hälfte an den zweiten Knochen:

{{< highlight "csharp" >}}
using Aspose.ThreeD.Deformers;
// Create a scene with a tall box mesh
var scene = new Scene();
var mesh = new Box(1, 8, 1).ToMesh();

// Skeleton: bone1 at the root, bone2 as its child
var bone1Node = scene.RootNode.CreateChildNode("bone1");
var bone2Node = bone1Node.CreateChildNode("bone2");

// Create the skin deformer, each bone is linked to a skeleton node
var skin = new SkinDeformer("skin");
var bone1 = new Bone("bone1");
bone1.Node = bone1Node;
var bone2 = new Bone("bone2");
bone2.Node = bone2Node;
skin.Bones.Add(bone1);
skin.Bones.Add(bone2);

// Blend weights per control point: lower half follows bone1, upper half follows bone2
for (int i = 0; i < mesh.ControlPoints.Count; i++)
{
    var cp = mesh.ControlPoints[i];
    double weight = cp.Y >= 0 ? 1.0 : 0.0;
    bone1.SetWeight(i, 1.0 - weight);
    bone2.SetWeight(i, weight);
}

// Attach the deformer to the mesh and add the mesh to the scene
mesh.Deformers.Add(skin);
scene.RootNode.CreateChildNode("skinned-box", mesh);

// Save to FBX, the skin and its bones are written as deformer clusters
scene.Save("skinned.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

# **Die Knochen animieren**
Knochen sind gewöhnliche Szenenknoten und können daher wie jeder andere Knoten per Keyframe-Animation animiert werden — die Animation der Transformation eines Knochenknotens deformiert das geskinnte Mesh, siehe [Hinzufügen einer Animationseigenschaft und Einrichten einer Zielkamera in einem 3D-Dokument](/3d/de/net/add-animation-property-and-setup-target-camera-in-3d-document/).

# **Hinweise zu Dateiformaten**
Skinning funktioniert in beiden Richtungen über FBX, wobei jeder Knochen als Deformer-Cluster geschrieben wird.

{% alert color="primary" %}

Der glTF-2.0-Exporteur schreibt derzeit keine Skins — eine Szene mit einem `SkinDeformer`, die als glTF 2.0 gespeichert wird, behält nur die Geometrie, ohne Warnung. Wenn Sie das Skelett in glTF benötigen, exportieren Sie vorerst nach FBX und konvertieren Sie mit einem externen Werkzeug.

{% /alert %}
