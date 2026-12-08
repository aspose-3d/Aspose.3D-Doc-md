---
title: "مثال البيانات الوصفية الهيكلية لـ glTF"
type: docs
linkTitle: "البيانات الوصفية الهيكلية لـ glTF"
description: "توضح هذه الصفحة كيفية قراءة البيانات الوصفية الهيكلية من ملف glTF باستخدام Aspose.3D for Java."
weight: 11
url: /ar/java/gltf-structural-metadata/
---

# قراءة البيانات الوصفية الهيكلية من ملفات glTF

يوضح هذا النموذج كيفية قراءة البيانات الوصفية الهيكلية من ملف glTF يحتوي على امتداد EXT_structural_metadata باستخدام واجهة Aspose.3D البرمجية.

## شرح الكود

يحمّل كود Java التالي مشهد glTF مع بيانات وصفية هيكلية، ثم يقرأ ويعرض معلومات عن جداول الخصائص وخصائصها:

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

بالنسبة للنموذج `ComplexTypes.gltf` — الذي يمرّر أنواع خصائص الامتداد: المصفوفة والقيمة المنطقية والسلسلة والتعداد — يُطبع:

```
property tables: 1
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : class [B = [B@...
example_fixed_length_ARRAY_BOOLEAN : class [Z = [Z@...
example_variable_length_ARRAY_STRING : class [Ljava.lang.String; = [...
example_fixed_length_ARRAY_ENUM : class [Ljava.lang.Enum; = [...
```

## المفاهيم الأساسية

### البيانات الوصفية الهيكلية
- توفر الفئة `StructuralMetadata` الوصول إلى البيانات الوصفية المعرّفة في امتداد EXT_structural_metadata
- تقرأ `StructuralMetadata.from(scene)` بيانات الامتداد المرفقة بمشهد محمّل؛ و`attach(scene)` تكتبها مرة أخرى
- يكشف الامتداد أيضًا خرائط المخطط `getClasses()` و`getEnums()` للملف

### جداول الخصائص
- ممثَّلة بالفئة `StructuralMetadata.PropertyTable`
- كل جدول لديه:
  - اسم
  - فئة وصفية (meta class) تحدد البنية
  - خريطة `getValues()` تحتوي بيانات الخصائص الفعلية

### الفئات الوصفية
- معرَّفة بالفئة `StructuralMetadata.ClassType`
- تصف بنية جدول الخصائص
- تحتوي مجموعة من تعريفات الخصائص
- يحدد كل تعريف:
  - اسم الخاصية
  - نوع الخاصية
  - سمات بيانات وصفية أخرى

### الوصول إلى الخصائص
- تُتاح الخصائص عبر خريطة `getValues()` لجدول الخصائص
- المفتاح هو اسم الخاصية كما عُرِّف في الفئة الوصفية
- تُسلَّم القيم كمصفوفات Java مكتوبة النوع (byte[] وboolean[] وString[] وEnumValue[]) للخصائص من النوع المصفوفة

يوضح هذا النموذج كيف يمكن استخدام Aspose.3D لقراءة ومعالجة البيانات الوصفية الهيكلية من ملفات glTF، مما يتيح للمطورين الوصول إلى المعلومات الدلالية الغنية المخزنة بجانب الهندسة ثلاثية الأبعاد.
