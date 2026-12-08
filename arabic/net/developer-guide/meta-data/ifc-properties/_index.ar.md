---
title: "دعم خصائص IFC"
type: docs
linkTitle: "دعم خصائص IFC"
description: "توضح صفحة التوثيق هذه كيفية قراءة الخصائص من ملف IFC باستخدام Aspose.3D for .NET."
weight: 15
url: /ar/net/ifc-properties/
---

## نظرة عامة

دعم خصائص IFC ميزة في Aspose.3D تتيح للمطورين قراءة مجموعات الخصائص وكميات العناصر المعرَّفة في ملفات IFC. تُخزَّن هذه الخصائص في كيانات `IFCPROPERTYSET` و `IFCELEMENTQUANTITY` ويمكن الوصول إليها عبر الأسلوب `A3DObject.GetProperty`.

## ما هو دعم خصائص IFC؟

في مخطط IFC يمكن لعناصر البناء أن تمتلك مجموعات خصائص مرتبطة (`IFCPROPERTYSET`) وكميات عناصر (`IFCELEMENTQUANTITY`). يربطها Aspose.3D بواجهة خصائص عامة، يكشفها عبر `A3DObject.GetProperty(string propertyName)`. هذا يمكّن من استرجاع قيم مثل تصنيف الحريق والانتقال الحراري وكميات المواد مباشرة من النموذج ثلاثي الأبعاد.

## لماذا استخدام دعم خصائص IFC؟

* الوصول إلى بيانات دلالية غنية دون تحليل ملف IFC يدوياً.
* تمكين العمليات اللاحقة مثل تقدير التكلفة وفحص الامتثال وتصدير البيانات.
* الجمع بين المعلومات الهندسية وغير الهندسية في سير عمل واحد.

## قراءة خصائص IFC

حمِّل ملف IFC وتجوّل تسلسل العقد واقرأ خصائص العنصر:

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

للملف النموذجي يكون الناتج للمثال مثلاً:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

حمل العناصر الإنشائية أيضاً خصائص أبعاد — مثلاً `ifc:Length` لإحدى عوارض هذا النموذج تُقرأ `82.5`.

### قراءة خاصية بالاسم

يعيد `GetProperty` قيمة الخاصية مباشرة، أو `null` عندما لا تكون موجودة. للتحقق من الوجود أولاً استخدم مجموعة الخصائص:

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

### ملاحظات

* أسماء الخصائص المعرفة في ملف IFC تحمل البادئة `ifc:` لتفادي التعارض مع الخصائص الأصلية.
* أسماء الخصائص حساسة لحالة الأحرف ويجب أن تطابق الأسماء المعرفة في ملف IFC.
* يعيد `GetProperty` قيمة من نوع `object`؛ حوِّلها إلى النوع المناسب (مثل `double` أو `string`) حسب الحاجة.
* يوضح هذا المثال قراءة الخصائص من `Node`؛ لكن أي سليل من `A3DObject` يمكنه استخدام `GetProperty`.
