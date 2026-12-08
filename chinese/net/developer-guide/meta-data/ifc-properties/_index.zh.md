---
title: "IFC 属性支持"
type: docs
linkTitle: "IFC 属性支持"
description: "本页演示如何使用 Aspose.3D for .NET 从 IFC 文件读取属性。"
weight: 15
url: /zh/net/ifc-properties/
---

## 概述

IFC 属性支持是 Aspose.3D 的一项功能,允许开发者读取 IFC 文件中定义的属性集和元素数量。这些属性存储在 `IFCPROPERTYSET` 和 `IFCELEMENTQUANTITY` 实体中,可通过 `A3DObject.GetProperty` 方法访问。

## 什么是 IFC 属性支持?

在 IFC 模式中,建筑元素可以拥有关联的属性集(`IFCPROPERTYSET`)和元素数量(`IFCELEMENTQUANTITY`)。Aspose.3D 将它们映射为通用属性接口,通过 `A3DObject.GetProperty(string propertyName)` 暴露。这使得可以直接从 3D 模型读取防火等级、热传导率或材料数量等值。

## 为什么使用 IFC 属性支持?

* 无需手动解析 IFC 文件即可访问丰富的语义数据。
* 支持成本估算、合规检查或数据导出等下游流程。
* 在单一工作流中结合几何与非几何信息。

## 读取 IFC 属性

加载 IFC 文件,遍历节点层级并读取元素的属性:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Utilities;

var scene = Scene.FromFile("sample.ifc");

// Collect the nodes and inspect their properties
var nodes = new System.Collections.Generic.Stack<Node>();
nodes.Push(scene.RootNode);
while (nodes.Count > 0)
{
    var node = nodes.Pop();
    foreach (Node child in node.ChildNodes)
        nodes.Push(child);

    foreach (var property in node.Properties)
    {
        if (property.Name.StartsWith("ifc:"))
            Console.WriteLine("{0}: {1} = {2}", node.Name, property.Name, property.Value);
    }
}
{{< /highlight >}}

对于示例文件,输出例如:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

结构构件还携带尺寸属性——例如本样例中一根梁的 `ifc:Length` 读回为 `82.5`。

### 按名称读取属性

`GetProperty` 直接返回属性的值,属性不存在时返回 `null`。要先检查是否存在,请使用属性集合:

{{< highlight "csharp" >}}
// Any node loaded from the IFC file - here the first node carrying ifc:Length
Node beam = /* pick a node from the walk above */;

// Get a property value by name, or null when absent
var length = beam.GetProperty("ifc:Length"); // 82.5 on this sample

// Or check existence first, then read the value
Property prop = beam.Properties.FindProperty("ifc:Length");
if (prop != null)
    Console.WriteLine($"Length: {prop.Value}"); // Length: 82.5
{{< /highlight >}}

### 注意事项

* IFC 文件中定义的属性名带有 `ifc:` 前缀,以避免与原生属性冲突。
* 属性名区分大小写,必须与 IFC 文件中定义的名称一致。
* `GetProperty` 返回 `object`;按需转换为相应类型(如 `double`、`string`)。
* 本示例演示从 `Node` 读取属性,但任何 `A3DObject` 的后代都可以使用 `GetProperty`。
