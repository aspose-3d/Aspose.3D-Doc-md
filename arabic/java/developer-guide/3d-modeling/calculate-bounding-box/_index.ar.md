---
title: "حساب صندوق الإحاطة"
type: docs
weight: 45
url: /ar/java/calculate-bounding-box/
description: "يتيح Aspose.3D for Java حساب صندوق الإحاطة لعقدة أو كيان — النطاق المحاذي للمحاور الذي يحيط بالهندسة؛ مفيد لتأطير الكاميرات والقص وقياس النماذج."
---

# **حساب صندوق الإحاطة**

صندوق الإحاطة هو النطاق المحاذي للمحاور الذي يحيط بجزء من الهندسة. يحسبه Aspose.3D من الهندسة الحقيقية للكيان عبر `getBoundingBox`، المتاح في `Entity` و`Node` معًا — مفيد للتأطير التلقائي للكاميرات أو القص حسب العرض أو قياس النموذج:

{{< highlight "java" >}}
Scene scene = new Scene(new Box(4, 6, 8).toMesh());
Node node = scene.getRootNode().getChildNodes().get(0);

BoundingBox bbox = node.getBoundingBox();
System.out.println("minimum : " + bbox.getMinimum());
System.out.println("maximum : " + bbox.getMaximum());
System.out.println("center  : " + bbox.getCenter());
System.out.println("size    : " + bbox.getSize());
{{< /highlight >}}

يتضمن استدعاء `getBoundingBox` على `Node` تقييم التحويل الخاص بالعقدة، لذا فإن تحجيم العقدة أو إزاحتها يحرك صندوقها وفقًا لذلك — استدعاؤها على العقدة الجذر للمشهد يعطي نطاق المشهد بأكمله:

{{< highlight "java" >}}
BoundingBox sceneBox = scene.getRootNode().getBoundingBox();
System.out.println("scene center: " + sceneBox.getCenter() + ", scene size: " + sceneBox.getSize());
{{< /highlight >}}

تكشف بنية `BoundingBox` أيضًا عن `scale` — أكبر قيمة إحداثية مطلقة لأي نقطة محتواة — وعن علم `extent` الذي يبلّغ مما إذا كان الصندوق فارغًا (لا هندسة) أم لانهائيًا.
