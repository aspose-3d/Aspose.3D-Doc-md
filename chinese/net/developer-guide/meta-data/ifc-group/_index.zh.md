---
title: "IFC 组支持"
type: docs
linkTitle: "IFC 组支持"
description: "本页演示如何使用 Aspose.3D for .NET 从 IFC 文件读取语义层级。"
weight: 14
url: /zh/net/ifc-group/
---

# IFC 组支持

## 概述

IFC 组是 Aspose.3D 新引入的功能,使开发者能够处理 IFC 文件中定义的语义组。与传统几何层级不同,IFC 组提供了一种以有意义的方式对建筑元素分组的方法,实现更丰富的数据提取和操作。

## 什么是 IFC 组?

在 IFC(Industry Foundation Classes)格式中,组用于创建基于语义的层级,将相关实体(如墙、门)归入同一标识符下。Aspose.3D 通过 `Group` 类暴露这些组,允许访问组的名称、语义信息和子节点。

## 为什么使用 IFC 组?

使用 IFC 组为原本纯几何的场景图添加语义上下文,使基于真实世界意义查询、过滤和处理建筑元素变得更加容易。它简化了提取特定建筑构件、应用材质覆盖或生成详细报告等任务。

## 访问组信息

IFC 文件加载后,组存储在场景的 `Library` 中——遍历它并检查每个组的名称、子组和关联节点:

{{< highlight "csharp" >}}
// Load an IFC file
var scene = Scene.FromFile("IFC4_sample_project_rvt_2022.ifc");

// Iterate over groups
foreach (Group group in scene.Library.Where(obj => obj is Group))
{
    Console.WriteLine($"Group Name: {group.Name}");
    Console.WriteLine($" Sub Groups: {group.Groups.Count}");
    Console.WriteLine($" Associated Nodes: {group.Nodes.Count}");
}
{{< /highlight >}}

## 示例代码

以下端到端示例加载一个 IFC 文件并打印语义层级——先打印顶层组,再打印其嵌套子组:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using System.Linq;

var scene = Scene.FromFile("IFC4_sample_project_rvt_2022.ifc");

void PrintGroup(Group group, string indent = "")
{
    Console.WriteLine($"{indent}{group.Name} (nodes: {group.Nodes.Count})");
    foreach (var child in group.Groups)
    {
        PrintGroup(child, indent + "  ");
    }
}

foreach (Group group in scene.Library.Where(obj => obj is Group).Cast<Group>().Where(g => g.Parent == null))
{
    PrintGroup(group);
}
{{< /highlight >}}

对于 Revit 导出的示例项目,输出为模型组结构,例如:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

加载 IFC 文件需要有效许可——试用限制下加载器会抛出 `TrialException`。

{{% /alert %}}
