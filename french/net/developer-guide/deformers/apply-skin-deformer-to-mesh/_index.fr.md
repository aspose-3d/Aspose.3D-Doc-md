---
title: Appliquer un déformeur de peau à un maillage
type: docs
weight: 10
url: /fr/net/apply-skin-deformer-to-mesh/
description: "Aspose.3D for .NET permet de lier un maillage à un squelette avec un SkinDeformer — chaque os contrôle un sous-ensemble des points de contrôle du maillage par pondération, permettant l'animation squelettique."
---

# **Appliquer un déformeur de peau à un maillage**
L'animation squelettique fonctionne en attachant un maillage à un squelette : un `SkinDeformer` lie les points de contrôle du maillage à un ou plusieurs os, et le déplacement des nœuds des os déplace les parties du maillage qu'ils influencent.

Chaque `Bone` du déformeur est lié à un `Node` de la scène — le nœud de l'os — via sa propriété `Node`. Chaque point de contrôle de la géométrie peut être lié à plusieurs os ; les poids de mélange par point de contrôle définissent l'influence de chaque os sur ce point.

# **Créer un maillage avec peau**
Cet exemple de code crée un maillage de boîte allongée, construit un squelette de deux os et lie la moitié inférieure du maillage au premier os et la moitié supérieure au second :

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

# **Animer les os**
Les os sont des nœuds de scène ordinaires et peuvent donc être animés par images clés comme tout autre nœud — animer la transformation du nœud d'un os déforme le maillage avec peau, voir [ajouter une propriété d'animation et configurer une caméra cible dans un document 3D](/3d/fr/net/add-animation-property-and-setup-target-camera-in-3d-document/).

# **Remarques sur les formats de fichiers**
La peau fonctionne dans les deux sens via FBX, où chaque os est écrit comme un cluster de déformeur.

{% alert color="primary" %}

L'exporteur glTF 2.0 n'écoute actuellement pas la peau — une scène avec un `SkinDeformer` enregistrée en glTF 2.0 ne conserve que la géométrie, sans avertissement. Si vous avez besoin du squelette en glTF, exportez en FBX et convertissez avec un outil externe pour l'instant.

{% /alert %}
