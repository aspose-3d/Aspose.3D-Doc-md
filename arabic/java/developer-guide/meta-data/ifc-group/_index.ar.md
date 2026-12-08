---
title: "دعم مجموعات IFC"
type: docs
linkTitle: "دعم مجموعات IFC"
description: "توضح هذه الصفحة كيفية قراءة التسلسل الهرمي الدلالي من ملف IFC باستخدام Aspose.3D for Java."
weight: 14
url: /ar/java/ifc-group/
---

# دعم مجموعات IFC

## نظرة عامة

مجموعات IFC ميزة في Aspose.3D تمكّن المطورين من العمل مع المجموعات الدلالية المعرّفة في ملفات IFC. وعلى خلاف التسلسل الهرمي الهندسي التقليدي، توفر مجموعات IFC طريقة لتمثيل عناصر البناء بتجميع ذي معنى، مما يتيح استخراج بيانات ومعالجة أغنى.

## ما هي مجموعة IFC؟

في صيغة IFC (Industry Foundation Classes) تُستخدم المجموعات لإنشاء تسلسل هرمي قائم على الدلالات يجمع الكيانات ذات الصلة (كالجدران والأبواب) تحت معرّف مشترك. تكشف Aspose.3D هذه المجموعات عبر الفئة `Group`، مما يتيح الوصول إلى اسم المجموعة ومعلوماتها الدلالية وعُدها التابعة.

## لماذا استخدام مجموعات IFC؟

يضيف استخدام مجموعات IFC سياقًا دلاليًا إلى رسم المشهد الهندسي الصرف، مما يسهّل الاستعلام عن عناصر البناء وتصفيتها ومعالجتها بناءً على معناها في العالم الحقيقي. يبسّط ذلك مهام مثل استخراج مكونات بناء محددة، أو تطبيق تجاوزات المواد، أو إنشاء تقارير مفصلة.

## الوصول إلى معلومات المجموعة

تُخزَّن المجموعات في `Library` الخاصة بالمشهد بعد تحميل ملف IFC — مرّ عليها وافحص اسم كل مجموعة ومجموعاتها الفرعية وعُدها المرتبطة:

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

## نموذج الشيفرة

يحمّل المثال الشامل التالي ملف IFC ويطبع التسلسل الهرمي الدلالي — المجموعات العليا أولًا ثم مجموعاتها الفرعية المتداخلة. الدالة العودية للطباعة هي تابع في صنفك:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group && ((Group) obj).getParent() == null) {
        printGroup((Group) obj, "");
    }
}
{{< /highlight >}}

مع تعريف الدالة العودية للطباعة بجانبها:

{{< highlight "java" >}}
void printGroup(Group group, String indent) {
    System.out.println(indent + group.getName() + " (nodes: " + group.getNodes().size() + ")");
    for (Group child : group.getGroups()) {
        printGroup(child, indent + "  ");
    }
}
{{< /highlight >}}

بالنسبة لمشروع نموذجي مُصدَّر من Revit، يطبع هذا بنية مجموعات النموذج، مثل:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

يتطلب تحميل ملفات IFC ترخيصًا صالحًا — في ظل قيود النسخة التجريبية يرمي المحمّل استثناء `TrialException`.

{{% /alert %}}
