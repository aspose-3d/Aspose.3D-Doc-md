---
title: "دعم خصائص IFC"
type: docs
linkTitle: "دعم خصائص IFC"
description: "توضح هذه الصفحة كيفية قراءة الخصائص من ملف IFC باستخدام Aspose.3D for Java."
weight: 15
url: /ar/java/ifc-properties/
---

## نظرة عامة

دعم خصائص IFC ميزة في Aspose.3D تتيح للمطورين قراءة مجموعات الخصائص وكميات العناصر المعرّفة في ملفات IFC. تُخزَّن هذه الخصائص في كيانات `IFCPROPERTYSET` و`IFCELEMENTQUANTITY` ويمكن الوصول إليها عبر التابع `A3DObject.getProperty`.

## ما هو دعم خصائص IFC؟

في مخطط IFC يمكن لعناصر البناء أن تمتلك مجموعات خصائص مرتبطة (`IFCPROPERTYSET`) وكميات عناصر (`IFCELEMENTQUANTITY`). يربطها Aspose.3D بواجهة خصائص عامة، مكشوفة عبر `A3DObject.getProperty(String propertyName)`. يتيح ذلك استرجاع قيم مثل التصنيف ضد الحريق أو النفاذية الحرارية أو كميات المواد مباشرة من النموذج ثلاثي الأبعاد.

## لماذا استخدام دعم خصائص IFC؟

* الوصول إلى بيانات دلالية غنية دون تحليل ملف IFC يدويًا.
* تمكين العمليات اللاحقة مثل تقدير التكلفة أو فحص الامتثال أو تصدير البيانات.
* دمج المعلومات الهندسية وغير الهندسية في سير عمل واحد.

## قراءة خصائص IFC

حمّل ملف IFC، وتجول في التسلسل الهرمي للعُد واقرأ خصائص العنصر:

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

بالنسبة للملف النموذجي يُطبع، مثلًا:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

تحمل العناصر الإنشائية أيضًا خصائص أبعاد — مثلًا يُقرأ `ifc:Length` كـ `82.5` على إحدى العوارض في هذا النموذج.

### قراءة خاصية بالاسم

يعيد `getProperty` قيمة الخاصية مباشرة، أو `null` عندما لا توجد الخاصية. للتحقق من الوجود أولًا، استخدم مجموعة الخصائص:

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

### ملاحظات

* أسماء الخصائص المعرّفة في ملف IFC مسبوقة بـ `ifc:` لتجنب التعارض مع الخصائص الأصلية.
* أسماء الخصائص حساسة لحالة الأحرف ويجب أن تطابق الأسماء المعرّفة في ملف IFC تمامًا.
* يعيد `getProperty` قيمة من النوع `Object`؛ حوّلها إلى النوع المناسب (مثل `Double` أو `String`) حسب الحاجة.
* يوضح هذا النموذج استرجاع الخصائص من `Node`؛ لكن أي صنف يرث من `A3DObject` يمكنه استخدام `getProperty`.
