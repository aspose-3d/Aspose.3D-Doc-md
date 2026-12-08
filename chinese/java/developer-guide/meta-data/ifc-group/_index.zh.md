---
title: "IFC 组支持"
type: docs
linkTitle: "IFC 组支持"
description: "本页演示如何使用 Aspose.3D for Java 从 IFC 文件读取语义层级。"
weight: 14
url: /zh/java/ifc-group/
---

# IFC 组支持

## 概述

IFC 组是 Aspose.3D 的一项功能,使开发者能够处理 IFC 文件中定义的语义组。与传统几何层级不同,IFC 组提供了一种以有意义的方式对建筑元素分组的方法,实现更丰富的数据提取和操作。

## 什么是 IFC 组?

在 IFC(Industry Foundation Classes)格式中,组用于创建基于语义的层级,将相关实体(如墙、门)归入同一标识符下。Aspose.3D 通过 `Group` 类暴露这些组,允许访问组的名称、语义信息和子节点。

## 为什么使用 IFC 组?

使用 IFC 组为原本纯几何的场景图添加语义上下文,使基于真实世界意义查询、过滤和处理建筑元素变得更加容易。它简化了提取特定建筑构件、应用材质覆盖或生成详细报告等任务。

## 访问组信息

IFC 文件加载后,组存储在场景的 `Library` 中——遍历它并检查每个组的名称、子组和关联节点:

{{< highlight "java" >}}
// Load an IFC file
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

// Iterate over groups
for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group) {
        Group group = (Group) obj;
        System.out.println("Group Name: " + group.getName());
        System.out.println(" Sub Groups: " + group.getGroups().size());
        System.out.println(" Associated Nodes: " + group.getNodes().size());
    }
}
{{< /highlight >}}

## 示例代码

以下端到端示例加载一个 IFC 文件并打印语义层级——先打印顶层组,再打印其嵌套子组。递归打印方法是您的类中的一个方法:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group && ((Group) obj).getParent() == null) {
        printGroup((Group) obj, "");
    }
}
{{< /highlight >}}

递归打印方法与其定义在一起:

{{< highlight "java" >}}
void printGroup(Group group, String indent) {
    System.out.println(indent + group.getName() + " (nodes: " + group.getNodes().size() + ")");
    for (Group child : group.getGroups()) {
        printGroup(child, indent + "  ");
    }
}
{{< /highlight >}}

对于 Revit 导出的示例项目,它会打印出模型组结构,例如:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

加载 IFC 文件需要有效许可——在试用限制下加载器会抛出 `TrialException`。

{{% /alert %}}
