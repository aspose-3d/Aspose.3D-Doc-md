---
title: "دعم مجموعات IFC"
type: docs
linkTitle: "دعم مجموعات IFC"
description: "توضح صفحة التوثيق هذه كيفية قراءة التسلسل الهرمي الدلالي من ملف IFC باستخدام Aspose.3D for .NET."
weight: 14
url: /ar/net/ifc-group/
---

# دعم مجموعات IFC

## نظرة عامة

مجموعات IFC ميزة جديدة في Aspose.3D تمكّن المطورين من العمل مع المجموعات الدلالية المعرَّفة في ملفات IFC. على عكس التسلسل الهرمي الهندسي التقليدي، توفر مجموعة IFC وسيلة لتمثيل عناصر البناء بتجميع ذي معنى، مما يتيح استخراج البيانات ومعالجتها بغنى أكبر.

## ما هي مجموعة IFC؟

في تنسيق IFC (Industry Foundation Classes)، تُستخدم المجموعات لإنشاء تسلسل هرمي قائم على الدلالات يجمع الكيانات المرتبطة (مثل الجدران والأبواب) تحت معرّف مشترك. يكشف Aspose.3D هذه المجموعات عبر الصف `Group`، مما يتيح الوصول إلى اسم المجموعة ومعلوماتها الدلالية وعقد الأبناء.

## لماذا استخدام مجموعات IFC؟

تضيف مجموعات IFC سياقاً دلالياً إلى مخطط المشهد الهندسي البحت، مما يسهل الاستعلام عن عناصر البناء وترشيحها ومعالجتها وفقاً لمعناها الواقعي. It تبسّط مهام مثل استخراج مكونات بناء محددة وتطبيق تجاوزات المواد وإنشاء تقارير مفصلة.

## الوصول إلى معلومات المجموعة

بعد تحميل ملف IFC تُخزَّن المجموعات في `Library` الخاصة بالمشهد — مرّر عليها وافحص اسم كل مجموعة ومجموعاتها الفرعية وعقدها المرتبطة:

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

## نموذج الكود

يحمل المثال الشامل التالي ملف IFC ويطبع التسلسل الهرمي الدلالي — المجموعات العلوية أولاً ثم مجموعاتها الفرعية المتداخلة:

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

لمشروع نموذجي مُصدَّر من Revit يطبع هذا بنية مجموعات النموذج، مثلاً:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

يتطلب تحميل ملفات IFC رخصة صالحة — تحت قيد التجربة يرمي المحمِّل `TrialException`.

{{% /alert %}}
