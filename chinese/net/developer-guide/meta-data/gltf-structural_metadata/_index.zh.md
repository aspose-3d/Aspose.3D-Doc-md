---
title: "glTF 结构化元数据示例"
type: docs
linkTitle: "glTF 结构化元数据"
description: "本页演示如何使用 Aspose.3D for .NET 从 glTF 文件读取结构化元数据。"
weight: 11
url: /zh/net/gltf-structural-metadata/
---

# 从 glTF 文件读取结构化元数据

本示例演示如何使用 Aspose.3D API 从包含 EXT_structural_metadata 扩展的 glTF 文件读取结构化元数据。

## 代码说明

以下 C# 代码加载带有结构化元数据的 glTF 场景,然后读取并显示属性表及其属性的信息:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Formats.GLTF;

// Load glTF scene with EXT_structural_metadata from file
var scene = Scene.FromFile("ComplexTypes.gltf");

// Load structural metadata from scene
var metadata = StructuralMetadata.From(scene);
Console.WriteLine("Dumping structural metadata from input glTF file:");

// Iterate through all property tables in the metadata
foreach (var propTable in metadata.PropertyTables)
{
    // Get the meta class of the property table
    Console.WriteLine($"Property Table {propTable.Name}, type name : {propTable.MetaClass.Name}");

    // Iterate through all properties defined in the meta class
    foreach (var propertyDefinition in propTable.MetaClass.Properties)
    {
        // Get the property data defined in EXT_structural_metadata
        object property = propTable.Values.ContainsKey(propertyDefinition.Name)
            ? propTable.Values[propertyDefinition.Name] : null;

        // Dump the property name, type and value
        Console.WriteLine($"{propertyDefinition.Name} : {propertyDefinition.Type} = {property}");
    }
}
{{< /highlight >}}

对于 `ComplexTypes.gltf` 样例——它演练了扩展的数组、布尔、字符串和枚举属性类型——输出为:

```
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : System.Byte[] = System.Byte[][]
example_fixed_length_ARRAY_BOOLEAN : System.Boolean[] = System.Boolean[][]
example_variable_length_ARRAY_STRING : System.String[] = System.String[][]
example_fixed_length_ARRAY_ENUM : System.Enum[] = Aspose.ThreeD.Formats.GLTF.StructuralMetadata+EnumValue[][]
```

## 关键概念

### 结构化元数据
- `StructuralMetadata` 类(位于 `Aspose.ThreeD.Formats.GLTF`)提供对 EXT_structural_metadata 扩展定义的元数据的访问
- `StructuralMetadata.From(scene)` 读取附加到已加载场景的扩展数据;`Attach(scene)` 将其写回
- 该扩展还暴露文件的 `Classes` 和 `Enums` 架构字典

### 属性表
- 由 `PropertyTable` 类表示
- 每个表有:
  - 一个名称
  - 一个定义结构的元类
  - 包含实际属性数据的 `Values` 字典

### 元类
- 由 `ClassType` 类定义
- 描述属性表的结构
- 包含属性定义的集合
- 每个定义指定:
  - 属性名称
  - 属性类型
  - 其他元数据属性

### 属性访问
- 属性通过属性表的 `Values` 字典访问
- 键是元类中定义的属性名称
- 数组类型属性的值以类型化数组(byte、bool、string、enum)交付

此示例演示 Aspose.3D 如何读取和处理 glTF 文件中的结构化元数据,使开发者能够访问与 3D 几何体一同存储的丰富语义信息。
