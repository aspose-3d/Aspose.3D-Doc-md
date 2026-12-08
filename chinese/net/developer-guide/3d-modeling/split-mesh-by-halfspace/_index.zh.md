---
title: "如何在 Aspose.3D 中通过半空间分割网格"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "了解如何使用 HalfSpace 平面在 Aspose.3D 中分割 3D 网格。"
url: /zh/net/split-mesh-by-halfspace/
weight: 10
---

# 在 Aspose.3D 中使用半空间分割网格

本教程演示如何使用 Aspose.3D 通过 HalfSpace 平面执行网格分割操作。该技术适用于根据空间条件提取 3D 模型的特定部分。

## 理解半空间操作

半空间(HalfSpace)表示由一个平面分隔出的无限空间。结合 Aspose.3D 的布尔运算,它可以提取网格中位于所定义平面某一侧的部分。

### 关键概念:
- **HalfSpace(半空间)**:表示由平面分隔的无限空间,由平面的 `Normal`(法向量)和平面上的一个 `Position`(位置点)定义
- **布尔运算**:用于提取相对于半空间的网格部分
- **正侧**:平面法向量所指向的一侧空间

{{% alert color="primary" %}}

布尔运算是许可功能——没有有效许可时会抛出 `TrialException`。请参阅[许可](https://docs.aspose.com/3d/net/licensing/)。

{{% /alert %}}

## 代码示例:使用半空间分割网格

以下 C# 代码演示如何创建一个简单的盒状网格并使用 HalfSpace 平面进行分割:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;
using Aspose.ThreeD.Utilities;

// Create a new 3D scene
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).ToMesh();
Node boxNode = scene.RootNode.CreateChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane — the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();

// Add the result to the scene and save
scene.RootNode.CreateChildNode("SplitResult", splitResult);
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);

Console.WriteLine("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

## 代码说明

### 命名空间要求
{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;  // Contains HalfSpace and BooleanOperator classes
using Aspose.ThreeD.Utilities; // Contains Vector3 utilities
{{< /highlight >}}

### 定义切割平面
1. **半空间的定义**:
   {{< highlight "csharp" >}}
   HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
   {{< /highlight >}}
   - 第一个参数是平面法向量,`(0, 0, 1)` 指向 +Z 方向
   - 第二个参数是平面上的一个点,因此该平面为 `z = 0.5`
   - 平面的正侧是 `z > 0.5` 的区域

### 执行操作
{{< highlight "csharp" >}}
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();
{{< /highlight >}}
- 对 `HalfSpace` 操作数执行 `Sub` 运算会返回网格位于平面正侧的部分
- 只保留的片段会作为新网格返回,原网格不会被修改

### 保存结果
{{< highlight "csharp" >}}
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
- 支持的格式包括 OBJ、STL、FBX、glTF 等

## 高级用法

### 获取切割的另一侧
{{< highlight "csharp" >}}
// Flip the plane normal to keep the part below z = 0.5 instead
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, -1), new Vector3(0, 0, 0.5));
{{< /highlight >}}

### 调整切割平面
{{< highlight "csharp" >}}
// Different orientation - angled cut at 45 degrees in the XZ plane
HalfSpace halfSpace = new HalfSpace(new Vector3(0.7071, 0, 0.7071), new Vector3(0, 0, 1));
{{< /highlight >}}

本实现演示了 Aspose.3D 使用 HalfSpace 平面进行网格分割的核心功能,可以根据空间条件精确提取 3D 几何体。
