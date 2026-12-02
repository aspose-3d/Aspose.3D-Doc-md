---
title: Tillämpa en skin-deformerare på ett mesh
type: docs
weight: 10
url: /sv/net/apply-skin-deformer-to-mesh/
description: "Aspose.3D for .NET låter dig binda ett mesh till ett skelett med en SkinDeformer — varje ben styr en delmängd av meshets kontrollpunkter via blendvikter, vilket möjliggör skelettanimation."
---

# **Tillämpa en skin-deformerare på ett mesh**
Skelettanimation fungerar genom att binda ett mesh till ett skelett: en `SkinDeformer` kopplar meshets kontrollpunkter till ett eller flera ben, och förflyttning av bennoderna förskjuter de delar av meshet som de påverkar.

Varje `Bone` i deformeraren är länkad till en `Node` i scenen — bennoden — via dess egenskap `Node`. Varje kontrollpunkt i geometrin kan bindas till mer än ett ben; blendvikterna per kontrollpunkt definierar hur starkt varje ben påverkar punkten.

# **Skapa ett skinat mesh**
Detta kodeexempel skapar ett långt box-mesh, bygger ett skelett med två ben och binder undre delen av meshet till det första benet och övre delen till det andra:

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

# **Animera benen**
Benen är vanliga scen-noder och kan därför animeras med nyckelbildsanimation som vilken annan nod som helst — att animera en bennods transform deformerar det skinade meshet, se [lägga till animationsegenskap och ställa in målkamera i ett 3D-dokument](/3d/sv/net/add-animation-property-and-setup-target-camera-in-3d-document/).

# **Anmärkningar om filformat**
Skinning fungerar i båda riktningarna via FBX, där varje ben skrivs som ett deformer-kluster.

{% alert color="primary" %}

glTF 2.0-exportören skriver för närvarande inte skin — en scen med en `SkinDeformer` som sparas som glTF 2.0 behåller bara geometrin, utan varning. Om du behöver skelettet i glTF, exportera till FBX och konvertera med ett externt verktyg för tillfället.

{% /alert %}
