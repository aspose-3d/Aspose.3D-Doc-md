---
title: حساب صندوق الإحاطة
type: docs
weight: 30
url: /ar/net/calculate-bounding-box/
description: "Aspose.3D for .NET يتيح حساب صندوق الإحاطة لعقدة أو كيان — النطاق المتوافق مع المحاور الذي يحيط بالهندسة، وهو مفيد لتأطير الكاميرات والقص وقياس النماذج."
---

# **حساب صندوق الإحاطة**

صندوق الإحاطة هو النطاق المتوافق مع المحاور الذي يحيط بجزء من الهندسة. يحسبه Aspose.3D من الهندسة الحقيقية للكيان عبر `GetBoundingBox`، المتاحة في `Entity` و `Node` معاً — وهو مفيد للتأطير التلقائي للكاميرات وقطع العرض وقياس النماذج:

{{< highlight "csharp" >}}
var scene = new Scene(new Box(4, 6, 8).ToMesh());
var node = scene.RootNode.ChildNodes[0];

BoundingBox bbox = node.GetBoundingBox();
Console.WriteLine("minimum : {0}", bbox.Minimum);
Console.WriteLine("maximum : {0}", bbox.Maximum);
Console.WriteLine("center  : {0}", bbox.Center);
Console.WriteLine("size    : {0}", bbox.Size);
{{< /highlight >}}

يتضمن `GetBoundingBox` على `Node` تقييم تحويل العقدة نفسها، لذا فإن تحجيم العقدة أو إزاحتها يحرك صندوقها وفقاً لذلك — واستدعاؤه على العقدة الجذر للمشهد يعطي نطاق المشهد بأكمله:

{{< highlight "csharp" >}}
BoundingBox sceneBox = scene.RootNode.GetBoundingBox();
Console.WriteLine("scene center: {0}, scene size: {1}", sceneBox.Center, sceneBox.Size);
{{< /highlight >}}

كما يكشف هيكل `BoundingBox` الخاصية `Scale` — أكبر قيمة إحداثية مطلقة لأي نقطة محتواة — وعلم `Extent` الذي يبلّغ عن كون الصندوق `Null` (لا هندسة) أو `Infinite`.
