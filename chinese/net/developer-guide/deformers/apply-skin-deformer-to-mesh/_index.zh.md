---
title: 对网格应用蒙皮变形器
type: docs
weight: 10
url: /zh/net/apply-skin-deformer-to-mesh/
description: "Aspose.3D for .NET 允许您使用 SkinDeformer 将网格绑定到骨架——每根骨骼通过混合权重控制网格控制点的一个子集，从而实现骨骼动画。"
---

# **对网格应用蒙皮变形器**
骨骼动画的工作原理是将网格附加到骨架：`SkinDeformer` 将网格的控制点绑定到一根或多根骨骼，移动骨骼节点会位移它们影响的网格部分。

变形器中的每个 `Bone` 通过其 `Node` 属性链接到场景中的一个 `Node`——即骨骼节点。几何体的每个控制点可以绑定到多根骨骼；每个控制点的混合权重定义每根骨骼对该点的影响程度。

# **创建蒙皮网格**
此代码示例创建一个长盒体网格，构建一个两骨骼骨架，并将网格的下半部分绑定到第一根骨骼、上半部分绑定到第二根骨骼：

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

# **为骨骼制作动画**
骨骼是普通的场景节点，因此可以像任何其他节点一样用关键帧动画为其制作动画——移动骨骼节点的变换会使蒙皮网格变形，请参阅[在 3D 文档中添加动画属性并设置目标摄像机](/3d/zh/net/add-animation-property-and-setup-target-camera-in-3d-document/)。

# **关于文件格式的说明**
蒙皮可以通过 FBX 往返保存，每根骨骼被写为一个变形器簇。

{% alert color="primary" %}

glTF 2.0 导出器目前不写入蒙皮——将带有 `SkinDeformer` 的场景保存为 glTF 2.0 只保留几何体，且不会发出警告。如果您需要在 glTF 中保留骨架，请先导出为 FBX，再用外部工具转换。

{% /alert %}
