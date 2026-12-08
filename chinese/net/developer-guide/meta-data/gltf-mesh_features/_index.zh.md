---
title: "glTF 网格特征示例"
type: docs
linkTitle: "glTF 网格特征"
description: "本页演示如何使用 Aspose.3D for .NET 创建带有 EXT_mesh_features 的 glTF 文件。"
weight: 10
url: /zh/net/gltf-mesh-features/
---

# 创建带有 EXT_mesh_features 的 glTF 文件

本示例演示如何使用 Aspose.3D API 创建带有 EXT_mesh_features 扩展的 glTF 文件。

## 代码说明

以下 C# 代码创建一个带控制点和多边形的网格,然后为控制点添加特征 ID,再保存为 glTF 文件:

{{< highlight "csharp" >}}
// This sample will create a glTF file with EXT_mesh_features
// First we create a mesh
var mesh = new Mesh();

// Add control points (vertices) to the mesh
// The first set of four points creates a square in the XY plane at y=1
mesh.ControlPoints.Add(new Vector4(0, 1, 0));  // Point 0
mesh.ControlPoints.Add(new Vector4(2, 1, 0));  // Point 1
mesh.ControlPoints.Add(new Vector4(2, 2, 0));  // Point 2
mesh.ControlPoints.Add(new Vector4(1, 2, 0));  // Point 3

// The second set of four points creates another square in the XY plane at y=0
mesh.ControlPoints.Add(new Vector4(3, 0, 0));  // Point 4
mesh.ControlPoints.Add(new Vector4(4, 0, 0));  // Point 5
mesh.ControlPoints.Add(new Vector4(4, 1, 0));  // Point 6
mesh.ControlPoints.Add(new Vector4(3, 1, 0));  // Point 7

// Create triangular faces (polygons) from the control points
// First square (points 0-3) is divided into two triangles
mesh.CreatePolygon(0, 1, 2);  // Triangle 0-1-2
mesh.CreatePolygon(0, 2, 3);  // Triangle 0-2-3

// Second square (points 4-7) is also divided into two triangles
mesh.CreatePolygon(4, 5, 6);  // Triangle 4-5-6
mesh.CreatePolygon(4, 6, 7);  // Triangle 4-6-7

// Then we create a user data element to store feature IDs
// This will associate feature IDs with control points
var featureId = (VertexElementUserData)mesh.CreateElement(
    VertexElementType.UserData,  // Element type
    MappingMode.ControlPoint,    // Apply to control points
    ReferenceMode.Direct         // Direct mapping (not indexed)
);

// Assign feature IDs to each control point
// First four points get ID 0, next four get ID 1
featureId.Data = new float[] { 0, 0, 0, 0, 1, 1, 1, 1 };

// Set the special attribute name that conforms to EXT_mesh_features specification
// The format _FEATURE_ID_<n> is recognized by the glTF exporter
featureId.Name = "_FEATURE_ID_0";

// Save the mesh to a glTF Binary (GLB) file
// The exporter will automatically generate the EXT_mesh_features extension data
new Scene(mesh).Save("mesh_feature.glb");
{{< /highlight >}}

导出的 GLB 在其 JSON 块中声明 `"extensionsUsed" : ["EXT_mesh_features"]`,并存储特征 ID,使支持 glTF 的工具能够按特征对网格几何体分组。

## 关键概念

### 网格创建
- `Mesh` 类表示多边形网格几何体
- 控制点定义网格的顶点
- `CreatePolygon` 方法在控制点之间创建三角面

### 特征 ID
- 特征 ID 允许对网格内的几何体分组
- 通过带特殊命名约定的 `VertexElementUserData` 实现
- `_FEATURE_ID_0` 表示这是一个特征 ID 流
- 可以用递增的索引创建多个特征 ID 流

### 数据赋值
- 特征 ID 存储为 float 值
- 每个控制点对应一个特征 ID 值
- 本示例使用两个不同的特征 ID:0 和 1

### 文件导出
- 保存为 GLB 格式会保留包括 EXT_mesh_features 在内的所有特征
- Aspose.3D 自动处理扩展的生成
- 生成的文件包含关于网格特征的元数据

此示例演示 Aspose.3D 如何创建利用 EXT_mesh_features 扩展进行高级 3D 数据表示的 glTF 文件。
