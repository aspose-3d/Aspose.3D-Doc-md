---
title: Applicare uno skin deformer a una mesh
type: docs
weight: 10
url: /it/net/apply-skin-deformer-to-mesh/
description: "Aspose.3D for .NET consente di collegare una mesh a uno scheletro con uno SkinDeformer — ogni osso controlla un sottoinsieme dei punti di controllo della mesh tramite pesi di blend, abilitando l'animazione scheletrica."
---

# **Applicare uno skin deformer a una mesh**
L'animazione scheletrica funziona collegando una mesh a uno scheletro: uno `SkinDeformer` vincola i punti di controllo della mesh a una o più ossa, e lo spostamento dei nodi delle ossa sposta le parti della mesh che influenzano.

Ogni `Bone` nel deformer è collegato a un `Node` della scena — il nodo dell'osso — tramite la sua proprietà `Node`. Ogni punto di controllo della geometria può essere vincolato a più di un osso; i pesi di blend per punto di controllo definiscono quanto ogni osso influenza quel punto.

# **Creare una mesh con skin**
Questo esempio di codice crea una mesh di box allungata, costruisce uno scheletro di due ossa e vincola la metà inferiore della mesh al primo osso e la metà superiore al secondo:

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

# **Animare le ossa**
Le ossa sono normali nodi della scena, quindi possono essere animate con animazione a keyframe come qualsiasi altro nodo — animare la trasformazione del nodo di un osso deforma la mesh con skin, vedere [aggiungere una proprietà di animazione e configurare una telecamera target in un documento 3D](/3d/it/net/add-animation-property-and-setup-target-camera-in-3d-document/).

# **Note sui formati di file**
Lo skin funziona in entrambe le direzioni tramite FBX, dove ogni osso viene scritto come cluster di deformer.

{% alert color="primary" %}

L'exporter glTF 2.0 attualmente non scrive lo skin: una scena con uno `SkinDeformer` salvata in glTF 2.0 conserva solo la geometria, senza avviso. Se serve lo scheletro in glTF, esportare in FBX e convertire con uno strumento esterno per ora.

{% /alert %}
