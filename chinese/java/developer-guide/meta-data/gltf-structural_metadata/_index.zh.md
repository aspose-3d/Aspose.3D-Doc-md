---
title: "glTF 结构化元数据示例"
type: docs
linkTitle: "glTF 结构化元数据"
description: "本页演示如何使用 Aspose.3D for Java 从 glTF 文件读取结构化元数据。"
weight: 11
url: /zh/java/gltf-structural-metadata/
---

# 从 glTF 文件读取结构化元数据

本示例演示如何使用 Aspose.3D API 从包含 EXT_structural_metadata 扩展的 glTF 文件读取结构化元数据。

## 代码说明

以下 Java 代码加载带有结构化元数据的 glTF 场景,然后读取并显示属性表及其属性的信息:

{{< highlight "java" >}}
// Load glTF scene with EXT_structural_metadata from file
Scene scene = Scene.fromFile("ComplexTypes.gltf");

// Load structural metadata from scene
StructuralMetadata metadata = StructuralMetadata.from(scene);
System.out.println("Dumping structural metadata from input glTF file:");

// Iterate through all property tables in the metadata
for (StructuralMetadata.PropertyTable propTable : metadata.getPropertyTables()) {
    // Get the meta class of the property table
    System.out.println("Property Table " + propTable.getName() + ", type name : "
            + propTable.getMetaClass().getName());

    // Iterate through all properties defined in the meta class
    for (StructuralMetadata.Property propertyDefinition : propTable.getMetaClass().getProperties()) {
        // Get the property data defined in EXT_structural_metadata
        Object property = propTable.getValues().containsKey(propertyDefinition.getName())
                ? propTable.getValues().get(propertyDefinition.getName()) : null;

        // Dump the property name, type and value
        System.out.println(propertyDefinition.getName() + " : " + propertyDefinition.getType() + " = " + property);
    }
}
{{< /highlight >}}

对于 `ComplexTypes.gltf` 样例——它演练了扩展的数组、布尔、字符串和枚举属性类型——输出为:

```
property tables: 1
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : class [B = [B@...
example_fixed_length_ARRAY_BOOLEAN : class [Z = [Z@...
example_variable_length_ARRAY_STRING : class [Ljava.lang.String; = [...
example_fixed_length_ARRAY_ENUM : class [Ljava.lang.Enum; = [...
```

## 关键概念

### 结构化元数据
- `StructuralMetadata` 类提供对 EXT_structural_metadata 扩展中定义的元数据的访问
- `StructuralMetadata.from(scene)` 读取附加到已加载场景的扩展数据;`attach(scene)` 将其写回
- 该扩展还暴露文件的 `getClasses()` 和 `getEnums()` 模式映射

### 属性表
- 由 `StructuralMetadata.PropertyTable` 类表示
- 每个表包含:
  - 一个名称
  - 一个定义结构的元类(meta class)
  - 一个包含实际属性数据的 `getValues()` 映射

### 元类
- 由 `StructuralMetadata.ClassType` 类定义
- 描述属性表的结构
- 包含一组属性定义
- 每个定义指定:
  - 属性的名称
  - 属性的类型
  - 其他元数据特性

### 属性访问
- 属性通过属性表的 `getValues()` 映射访问
- 键是元类中定义的属性名
- 数组类型的属性值以强类型 Java 数组(byte[]、boolean[]、String[]、EnumValue[])形式提供

本示例演示如何使用 Aspose.3D 读取和处理 glTF 文件中的结构化元数据,让开发者能够访问与 3D 几何体一同存储的丰富语义信息。
