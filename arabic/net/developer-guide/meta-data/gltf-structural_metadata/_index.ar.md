---
title: "مثال البيانات الوصفية الهيكلية لـ glTF"
type: docs
linkTitle: "البيانات الوصفية الهيكلية لـ glTF"
description: "توضح هذه الصفحة كيفية قراءة البيانات الوصفية الهيكلية من ملف glTF باستخدام Aspose.3D for .NET."
weight: 11
url: /ar/net/gltf-structural-metadata/
---

# قراءة البيانات الوصفية الهيكلية من ملفات glTF

يوضح هذا النموذج كيفية قراءة البيانات الوصفية الهيكلية من ملف glTF يحتوي امتداد EXT_structural_metadata باستخدام واجهة برمجة Aspose.3D.

## شرح الكود

ينشئ كود C# التالي مشهد glTF مع بيانات وصفية هيكلية، ثم يقرأ ويعرض معلومات عن جداول الخصائص وخصائصها:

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

لنموذج `ComplexTypes.gltf` — الذي يمارس أنواع خصائص المصفوفة والمنطقية والسلسلة والتعداد في الامتداد — يكون الناتج:

```
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : System.Byte[] = System.Byte[][]
example_fixed_length_ARRAY_BOOLEAN : System.Boolean[] = System.Boolean[][]
example_variable_length_ARRAY_STRING : System.String[] = System.String[][]
example_fixed_length_ARRAY_ENUM : System.Enum[] = Aspose.ThreeD.Formats.GLTF.StructuralMetadata+EnumValue[][]
```

## المفاهيم الأساسية

### البيانات الوصفية الهيكلية
- يوفر الصف `StructuralMetadata` (في `Aspose.ThreeD.Formats.GLTF`) الوصول إلى البيانات الوصفية المعرفة بامتداد EXT_structural_metadata
- يقرأ `StructuralMetadata.From(scene)` بيانات الامتداد المرفقة بمشهد محمَّل؛ ويكتبها `Attach(scene)`
- يكشف الامتداد أيضاً قاموسي `Classes` و `Enums` لملف المخطط

### جداول الخصائص
- يمثلها الصف `PropertyTable`
- لكل جدول:
  - اسم
  - فئة وصفية تحدد البنية
  - قاموس `Values` يحتوي بيانات الخصائص الفعلية

### الفئات الوصفية
- يعرّفها الصف `ClassType`
- تصف بنية جدول الخصائص
- تحتوي مجموعة من تعريفات الخصائص
- يحدد كل تعريف:
  - اسم الخاصية
  - نوع الخاصية
  - سمات بيانات وصفية أخرى

### الوصول إلى الخصائص
- تُقرأ الخصائص عبر قاموس `Values` لجدول الخصائص
- المفتاح هو اسم الخاصية كما عُرِّف في الفئة الوصفية
- تُسلَّم القيم كمصفوفات مطابقة للنوع (byte و bool و string و enum) لخصائص المصفوفة

يوضح هذا المثال كيف يمكن لـ Aspose.3D قراءة ومعالجة البيانات الوصفية الهيكلية من ملفات glTF، مما يتيح للمطورين الوصول إلى معلومات دلالية غنية مخزنة بجانب الهندسة ثلاثية الأبعاد.
