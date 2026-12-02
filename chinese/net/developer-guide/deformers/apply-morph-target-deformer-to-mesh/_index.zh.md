---
title: 对网格应用变形目标变形器
type: docs
weight: 20
url: /zh/net/apply-morph-target-deformer-to-mesh/
description: "Aspose.3D for .NET 允许您使用 MorphTargetDeformer 为网格添加变形目标——预定义的目标形状按权重混合到网格上，实现面部表情等效果。"
---

# **对网格应用变形目标变形器**
变形目标变形器将一个或多个预定义的目标形状混合到网格上，由每个目标的权重控制。这是面部表情或形状关键帧动画等效果的标准机制。

`MorphTargetDeformer` 包含一个或多个 `MorphTargetChannel`。每个通道有一个目标形状列表——与基础网格具有相同顶点布局的 `Shape` 实例——以及一个权重列表，每个目标一个权重。

# **添加变形目标**
此代码示例创建一个盒体网格，并添加一个位置放大两倍、以权重 0.7 混合的变形目标：

{{< highlight "csharp" >}}
using Aspose.ThreeD.Deformers;
// Create a scene with a box mesh
var scene = new Scene();
var mesh = new Box(1, 1, 1).ToMesh();

// Morph target: same vertex layout with positions scaled by 2, built as a Shape
var controlPoints = new Vector3[mesh.ControlPoints.Count];
for (int i = 0; i < mesh.ControlPoints.Count; i++)
{
    var cp = mesh.ControlPoints[i];
    controlPoints[i] = new Vector3(cp.X * 2, cp.Y * 2, cp.Z * 2);
}
var target = Shape.FromControlPoints(controlPoints);

// Create the morph target deformer with one channel
var deformer = new MorphTargetDeformer("morph");
var channel = new MorphTargetChannel("squeeze");
channel.Targets.Add(target);
channel.Weights.Add(0.7);
deformer.Channels.Add(channel);

// Attach the deformer to the mesh and add the mesh to the scene
mesh.Deformers.Add(deformer);
scene.RootNode.CreateChildNode("morph-box", mesh);

// Save to FBX, the morph target is written as a BlendShape deformer
scene.Save("morph.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

# **关于文件格式的说明**
变形目标可以通过 FBX 往返保存，变形器被写为一个 `BlendShape`，每个通道写为一个 `BlendShapeChannel`。
