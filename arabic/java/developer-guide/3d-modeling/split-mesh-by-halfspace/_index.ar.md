---
title: "كيفية تقسيم الشبكة باستخدام HalfSpace في Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "تعلّم كيفية تقسيم الشبكات ثلاثية الأبعاد باستخدام مستويات HalfSpace في Aspose.3D"
url: /ar/java/split-mesh-by-halfspace/
weight: 10
---

# تقسيم الشبكات باستخدام HalfSpace في Aspose.3D

توضّح هذه الدورة التدريبية كيفية استخدام Aspose.3D لتنفيذ عمليات تقسيم الشبكات باستخدام مستويات HalfSpace. هذه التقنية مفيدة لاستخراج أجزاء محددة من نموذج ثلاثي الأبعاد بناءً على معايير مكانية.

## فهم عمليات HalfSpace

يمثل HalfSpace (نصف الفضاء) فضاءً لانهائيًا مقسومًا بمستوٍ. وعند دمجه مع العمليات المنطقية (Boolean) في Aspose.3D، يتيح لك استخراج أجزاء الشبكة الموجودة على أحد جانبي المستوى المحدد.

### المفاهيم الأساسية:
- **HalfSpace**: يمثل فضاءً لانهائيًا مقسومًا بمستوٍ، ويُعرَّف بواسطة `normal` (المتجه العمودي) ونقطة `position` على المستوى
- **العمليات المنطقية**: تُستخدم لاستخراج أجزاء الشبكة بالنسبة إلى HalfSpace
- **الجانب الموجب**: جزء الفضاء الذي يشير إليه المتجه العمودي للمستوى

{{% alert color="primary" %}}

العمليات المنطقية ميزة مرخصة — بدون ترخيص صالح تُرمي العملية استثناء `TrialException`. راجع [الترخيص](https://docs.aspose.com/3d/java/licensing/).

{{% /alert %}}

## مثال برمجي: تقسيم شبكة باستخدام HalfSpace

يوضّح الكود التالي كيفية إنشاء شبكة صندوق بسيطة وتقسيمها باستخدام مستوى HalfSpace:

{{< highlight "java" >}}
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).toMesh();
Node boxNode = scene.getRootNode().createChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace();
halfSpace.setNormal(new Vector3(0, 0, 1));
halfSpace.setPosition(new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane - the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.setOperator(BooleanOperation.SUB);
op.setFirst(BooleanOperand.of(boxNode));
op.setSecond(BooleanOperand.of(halfSpace));
Mesh splitResult = op.toMesh();

// Add the result to the scene and save
scene.getRootNode().createChildNode("SplitResult", splitResult);
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONTOBJ);

System.out.println("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

### تعريف مستوى القطع
- المتجه العمودي للمستوى، `(0, 0, 1)`، يشير إلى اتجاه +Z
- الموقع هو نقطة على المستوى، لذا فإن المستوى هو `z = 0.5`
- الجانب الموجب للمستوى هو المنطقة التي تكون فيها `z > 0.5`

### تنفيذ العملية
- تُرجع عملية `SUB` مع معامل `HalfSpace` جزء الشبكة الواقع على الجانب الموجب للمستوى
- يُعاد الجزء المحتفَظ به فقط كشبكة جديدة، ولا تُعدَّل الشبكة الأصلية

### حفظ النتيجة
- تشمل الصيغ المدعومة OBJ وSTL وFBX وglTF وغيرها

## الاستخدام المتقدم

### الحصول على الجانب الآخر من القطع

اعكس المتجه العمودي للمستوى للاحتفاظ بالجزء الموجود تحت `z = 0.5` بدلًا من ذلك:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0, 0, -1));
{{< /highlight >}}

### ضبط مستوى القطع

اتجاه مختلف — قطع مائل بزاوية 45 درجة في المستوى XZ:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0.7071, 0, 0.7071));
halfSpace.setPosition(new Vector3(0, 0, 1));
{{< /highlight >}}

توضّح هذه التنفيذات الوظيفة الأساسية لإمكانات تقسيم الشبكات في Aspose.3D باستخدام مستويات HalfSpace، مما يتيح استخراج الهندسة ثلاثية الأبعاد بدقة بناءً على معايير مكانية.
