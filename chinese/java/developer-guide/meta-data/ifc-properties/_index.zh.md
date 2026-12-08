---
title: "IFC 属性支持"
type: docs
linkTitle: "IFC 属性支持"
description: "本页演示如何使用 Aspose.3D for Java 从 IFC 文件读取属性。"
weight: 15
url: /zh/java/ifc-properties/
---

## 概述

IFC 属性支持是 Aspose.3D 的一项功能,允许开发者读取 IFC 文件中定义的属性集和元素数量。这些属性存储在 `IFCPROPERTYSET` 和 `IFCELEMENTQUANTITY` 实体中,可通过 `A3DObject.getProperty` 方法访问。

## 什么是 IFC 属性支持?

在 IFC 模式中,建筑元素可以拥有关联的属性集(`IFCPROPERTYSET`)和元素数量(`IFCELEMENTQUANTITY`)。Aspose.3D 将它们映射为通用属性接口,通过 `A3DObject.getProperty(String propertyName)` 暴露。这使得可以直接从 3D 模型读取防火等级、热传导率或材料数量等值。

## 为什么使用 IFC 属性支持?

* 无需手动解析 IFC 文件即可访问丰富的语义数据。
* 支持成本估算、合规检查或数据导出等下游流程。
* 在单一工作流中结合几何与非几何信息。

## 读取 IFC 属性

加载 IFC 文件,遍历节点层级并读取元素的属性:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("sample.ifc");

// Collect the nodes and inspect their properties
java.util.Deque<Node> stack = new java.util.ArrayDeque<>();
stack.push(scene.getRootNode());
while (!stack.isEmpty()) {
    Node node = stack.pop();
    for (Node child : node.getChildNodes())
        stack.push(child);

    for (Property property : node.getProperties()) {
        if (property.getName().startsWith("ifc:"))
            System.out.println(node.getName() + ": " + property.getName() + " = " + property.getValue());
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

结构构件还携带尺寸属性——例如在本示例的一根梁上,`ifc:Length` 读回为 `82.5`。

### 按名称读取属性

`getProperty` 直接返回属性的值,属性不存在时返回 `null`。要先检查属性是否存在,可使用属性集合:

{{< highlight "java" >}}
// Any node loaded from the IFC file - here the first node carrying ifc:Length
Node beam = /* pick a node from the walk above */;

// Get a property value by name, or null when absent
Object length = beam.getProperty("ifc:Length"); // 82.5 on this sample

// Or check existence first, then read the value
Property prop = beam.getProperties().findProperty("ifc:Length");
if (prop != null)
    System.out.println("Length: " + prop.getValue()); // Length: 82.5
{{< /highlight >}}

### 说明

* IFC 文件中定义的属性名带有 `ifc:` 前缀,以避免与原生属性冲突。
* 属性名区分大小写,必须与 IFC 文件中定义的名称完全匹配。
* `getProperty` 返回 `Object`;必要时转换为相应类型(如 `Double`、`String`)。
* 本示例代码演示从 `Node` 读取属性;但 `A3DObject` 的任何后代类型都可以使用 `getProperty`。
