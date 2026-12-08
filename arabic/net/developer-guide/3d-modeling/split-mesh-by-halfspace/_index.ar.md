---
title: "كيفية تقسيم الشبكة باستخدام HalfSpace في Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "تعلّم كيفية تقسيم الشبكات ثلاثية الأبعاد باستخدام مستويات HalfSpace في Aspose.3D"
url: /ar/net/split-mesh-by-halfspace/
weight: 10
---

# تقسيم الشبكات باستخدام HalfSpace في Aspose.3D

توضّح هذه الدورة التدريبية كيفية استخدام Aspose.3D لتنفيذ عمليات تقسيم الشبكات باستخدام مستويات HalfSpace. هذه التقنية مفيدة لاستخراج أجزاء محددة من نموذج ثلاثي الأبعاد بناءً على معايير مكانية.

## فهم عمليات HalfSpace

يمثل HalfSpace (نصف الفضاء) فضاءً لانهائيًا مقسومًا بمستوٍ. وعند دمجه مع العمليات المنطقية (Boolean) في Aspose.3D، يتيح لك استخراج أجزاء الشبكة الموجودة على أحد جانبي المستوى المحدد.

### المفاهيم الأساسية:
- **HalfSpace**: يمثل فضاءً لانهائيًا مقسومًا بمستوٍ، ويُعرَّف بواسطة `Normal` (المتجه العمودي) ونقطة `Position` على المستوى
- **العمليات المنطقية**: تُستخدم لاستخراج أجزاء الشبكة بالنسبة إلى HalfSpace
- **الجانب الموجب**: جزء الفضاء الذي يشير إليه المتجه العمودي للمستوى

{{% alert color="primary" %}}

العمليات المنطقية ميزة مرخصة — بدون ترخيص صالح تُرمي العملية استثناء `TrialException`. راجع [الترخيص](https://docs.aspose.com/3d/net/licensing/).

{{% /alert %}}

## مثال برمجي: تقسيم شبكة باستخدام HalfSpace

يوضّح كود C# التالي كيفية إنشاء شبكة صندوق بسيطة وتقسيمها باستخدام مستوى HalfSpace:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;
using Aspose.ThreeD.Utilities;

// Create a new 3D scene
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).ToMesh();
Node boxNode = scene.RootNode.CreateChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane — the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();

// Add the result to the scene and save
scene.RootNode.CreateChildNode("SplitResult", splitResult);
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);

Console.WriteLine("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

## شرح الكود

### متطلبات مساحات الأسماء
{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;  // Contains HalfSpace and BooleanOperator classes
using Aspose.ThreeD.Utilities; // Contains Vector3 utilities
{{< /highlight >}}

### تعريف مستوى القطع
1. **تعريف HalfSpace**:
   {{< highlight "csharp" >}}
   HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
   {{< /highlight >}}
   - المعامل الأول هو المتجه العمودي للمستوى، `(0, 0, 1)` يشير إلى اتجاه +Z
   - المعامل الثاني هو نقطة على المستوى، لذا فإن المستوى هو `z = 0.5`
   - الجانب الموجب للمستوى هو المنطقة التي تكون فيها `z > 0.5`

### تنفيذ العملية
{{< highlight "csharp" >}}
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();
{{< /highlight >}}
- تُرجع عملية `Sub` مع معامل `HalfSpace` جزء الشبكة الواقع على الجانب الموجب للمستوى
- يُعاد الجزء المحتفَظ به فقط كشبكة جديدة، ولا تُعدَّل الشبكة الأصلية

### حفظ النتيجة
{{< highlight "csharp" >}}
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
- تشمل الصيغ المدعومة OBJ وSTL وFBX وglTF وغيرها

## الاستخدام المتقدم

### الحصول على الجانب الآخر من القطع
{{< highlight "csharp" >}}
// Flip the plane normal to keep the part below z = 0.5 instead
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, -1), new Vector3(0, 0, 0.5));
{{< /highlight >}}

### ضبط مستوى القطع
{{< highlight "csharp" >}}
// Different orientation - angled cut at 45 degrees in the XZ plane
HalfSpace halfSpace = new HalfSpace(new Vector3(0.7071, 0, 0.7071), new Vector3(0, 0, 1));
{{< /highlight >}}

توضّح هذه التنفيذات الوظيفة الأساسية لإمكانات تقسيم الشبكات في Aspose.3D باستخدام مستويات HalfSpace، مما يتيح استخراج الهندسة ثلاثية الأبعاد بدقة بناءً على معايير مكانية.
