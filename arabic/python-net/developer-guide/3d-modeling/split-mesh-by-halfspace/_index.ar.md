---
title: "كيفية تقسيم الشبكة باستخدام HalfSpace في Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "تعلّم كيفية تقسيم الشبكات ثلاثية الأبعاد باستخدام مستويات HalfSpace في Aspose.3D"
url: /ar/python-net/split-mesh-by-halfspace/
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

العمليات المنطقية ميزة مرخصة — بدون ترخيص صالح تُرمي العملية استثناء `TrialException`. راجع [الترخيص](https://docs.aspose.com/3d/python-net/licensing/).

{{% /alert %}}

## مثال برمجي: تقسيم شبكة باستخدام HalfSpace

يوضّح الكود التالي كيفية إنشاء شبكة صندوق بسيطة وتقسيمها باستخدام مستوى HalfSpace:

{{< highlight "python" >}}
from aspose.threed import License, Scene, FileFormat
from aspose.threed.entities import Box, HalfSpace, BooleanOperation, BooleanOperator, BooleanOperand
from aspose.threed.utilities import Vector3

scene = Scene()

# Create a box mesh
box_mesh = Box(2.0, 2.0, 2.0).to_mesh()
box_node = scene.root_node.create_child_node("Box", box_mesh)

# Create a half space whose plane passes through (0, 0, 0.5)
# and whose normal points to +Z
half_space = HalfSpace(Vector3(0.0, 0.0, 1.0), Vector3(0.0, 0.0, 0.5))

# Cut the box with the half space, this keeps the part of the box
# on the positive side of the plane - the part above z = 0.5
op = BooleanOperator()
op.operator = BooleanOperation.SUB
op.first = BooleanOperand.of(box_node)
op.second = BooleanOperand.of(half_space)
split_result = op.to_mesh()

# Add the result to the scene and save
scene.root_node.create_child_node("SplitResult", split_result)
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONT_OBJ)

print("Mesh split using HalfSpace completed successfully.")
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

{{< highlight "python" >}}
half_space.normal = Vector3(0.0, 0.0, -1.0)
{{< /highlight >}}

### ضبط مستوى القطع

اتجاه مختلف — قطع مائل بزاوية 45 درجة في المستوى XZ:

{{< highlight "python" >}}
half_space.normal = Vector3(0.7071, 0.0, 0.7071)
half_space.position = Vector3(0.0, 0.0, 1.0)
{{< /highlight >}}

توضّح هذه التنفيذات الوظيفة الأساسية لإمكانات تقسيم الشبكات في Aspose.3D باستخدام مستويات HalfSpace، مما يتيح استخراج الهندسة ثلاثية الأبعاد بدقة بناءً على معايير مكانية.
