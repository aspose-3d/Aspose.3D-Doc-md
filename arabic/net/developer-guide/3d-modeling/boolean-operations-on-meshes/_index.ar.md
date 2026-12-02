---
title: العمليات المنطقية على الشبكات
type: docs
weight: 20
url: /ar/net/boolean-operations-on-meshes/
description: "يمكن لـ Aspose.3D for .NET تنفيذ العمليات المنطقية على الشبكات — الاتحاد والتقاطع والطرح — وقطع الشبكات بنصف فراغ."
---

{% alert color="primary" %}

 هذه الميزة مدعومة في الإصدار 25.3 أو أحدث.

{% /alert %}
# **العمليات المنطقية على الشبكات**
يتيح Aspose.3D for .NET تطبيق العمليات المنطقية على الشبكات من خلال الصف `BooleanOperator`. أنواع العمليات المدعومة معرفة في العد `BooleanOperation`:

- `ADD` — اتحاد شبكتين
- `INTERSECT` — الحجم المشترك بين شبكتين
- `SUB` — الشبكة الأولى ناقص الشبكة الثانية

يمكن أن يكون كل معامل في العملية المنطقية نسخة من `Node` أو أي كيان يطبق `IMeshConvertible` (مثل `Mesh`) أو `HalfSpace`. لشبكتين عاديتين، يطبق الأسلوب الساكن `Mesh.DoBoolean` العملية مباشرةً ويقبل مصفوفة تحويل لكل معامل.

{% alert color="primary" %}

تتطلب العمليات المنطقية شبكات manifold. يمكنك فحص الشبكة بالأسلوب `Mesh.IsManifold()` قبل تطبيق العملية، انظر [التحقق من الشبكات وتحسينها](/3d/ar/net/validate-and-optimize-meshes/).

{% /alert %}
# **اتحاد شبكتين متداخلتين**
يحسب مثال الكود هذا اتحاد شبكتي صندوق متداخلتين:

{{< highlight "csharp" >}}
// Create two overlapping box meshes
var a = new Box(1, 1, 1).ToMesh();
var b = new Box(1, 1, 1).ToMesh();
// Translate the second box by (0.25, 0, 0) so the two boxes overlap
var transform = new Matrix4(
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    0.25, 0, 0, 1);
// Union of the two boxes
var union = Mesh.DoBoolean(BooleanOperation.Add, a, transform, b, null);
Console.WriteLine("The union mesh has {0} polygons", union.PolygonCount);
{{< /highlight >}}

# **قطع شبكة بنصف فراغ**
يمثل `HalfSpace` فراغًا لانهائيًا مقسومًا بمستوٍ، معرفًا بـ`Normal` و`Position` على المستوى. قطع الشبكة بنصف فراغ يحتفظ بجزء الشبكة على الجانب الموجب للمستوى — الجانب الذي تشير إليه النقطة العمودية. استخدم العملية `BooleanOperation.Sub` مع معامل `HalfSpace`:

{{< highlight "csharp" >}}
// Create a scene with a box mesh
var scene = new Scene();
var boxNode = scene.RootNode.CreateChildNode("box", new Box(2, 2, 2).ToMesh());
// Define a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
var halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
// Cut the box, this keeps the part of the box above z = 0.5
var op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh cut = op.ToMesh();
Console.WriteLine("The cut mesh has {0} polygons", cut.PolygonCount);
{{< /highlight >}}
