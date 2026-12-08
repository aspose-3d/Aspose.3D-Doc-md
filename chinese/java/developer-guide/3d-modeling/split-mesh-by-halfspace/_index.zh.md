---
title: "如何在 Aspose.3D 中通过半空间分割网格"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "了解如何使用 HalfSpace 平面在 Aspose.3D 中分割 3D 网格。"
url: /zh/java/split-mesh-by-halfspace/
weight: 10
---

# 在 Aspose.3D 中使用半空间分割网格

本教程演示如何使用 Aspose.3D 通过 HalfSpace 平面执行网格分割操作。该技术适用于根据空间条件提取 3D 模型的特定部分。

## 理解半空间操作

半空间(HalfSpace)表示由一个平面分隔出的无限空间。结合 Aspose.3D 的布尔运算,它可以提取网格中位于所定义平面某一侧的部分。

### 关键概念:
- **HalfSpace(半空间)**:表示由平面分隔的无限空间,由平面的 `normal`(法向量)和平面上的一个 `position`(位置点)定义
- **布尔运算**:用于提取相对于半空间的网格部分
- **正侧**:平面法向量所指向的一侧空间

{{% alert color="primary" %}}

布尔运算是许可功能——没有有效许可时会抛出 `TrialException`。请参阅[许可](https://docs.aspose.com/3d/java/licensing/)。

{{% /alert %}}

## 代码示例:使用半空间分割网格

以下代码演示如何创建一个简单的盒状网格并使用 HalfSpace 平面进行分割:

{{< highlight "java" >}}
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).toMesh();
Node boxNode = scene.getRootNode().createChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace();
halfSpace.setNormal(new Vector3(0, 0, 1));
halfSpace.setPosition(new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane - the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.setOperator(BooleanOperation.SUB);
op.setFirst(BooleanOperand.of(boxNode));
op.setSecond(BooleanOperand.of(halfSpace));
Mesh splitResult = op.toMesh();

// Add the result to the scene and save
scene.getRootNode().createChildNode("SplitResult", splitResult);
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONTOBJ);

System.out.println("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

### 定义切割平面
- 平面法向量 `(0, 0, 1)` 指向 +Z 方向
- 位置是平面上的一个点,因此该平面为 `z = 0.5`
- 平面的正侧是 `z > 0.5` 的区域

### 执行操作
- 对 `HalfSpace` 操作数执行 `SUB` 运算会返回网格位于平面正侧的部分
- 只保留的片段会作为新网格返回,原网格不会被修改

### 保存结果
- 支持的格式包括 OBJ、STL、FBX、glTF 等

## 高级用法

### 获取切割的另一侧

翻转平面法向量,改为保留 `z = 0.5` 以下的部分:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0, 0, -1));
{{< /highlight >}}

### 调整切割平面

不同的方向——XZ 平面内 45 度的斜切:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0.7071, 0, 0.7071));
halfSpace.setPosition(new Vector3(0, 0, 1));
{{< /highlight >}}

本实现演示了 Aspose.3D 使用 HalfSpace 平面进行网格分割的核心功能,可以根据空间条件精确提取 3D 几何体。
