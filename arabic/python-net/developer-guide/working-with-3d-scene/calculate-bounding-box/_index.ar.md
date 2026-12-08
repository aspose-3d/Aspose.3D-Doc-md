---
title: "حساب صندوق الإحاطة"
type: docs
weight: 30
url: /ar/python-net/calculate-bounding-box/
description: "يتيح Aspose.3D for Python via .NET حساب صندوق الإحاطة لعقدة أو كيان — النطاق المحاذي للمحاور الذي يحيط بالهندسة؛ مفيد لتأطير الكاميرات والقص وقياس النماذج."
---

# **حساب صندوق الإحاطة**

صندوق الإحاطة هو النطاق المحاذي للمحاور الذي يحيط بجزء من الهندسة. يحسبه Aspose.3D من الهندسة الحقيقية للكيان عبر `get_bounding_box`، المتاح في الكيانات والعُد معًا — مفيد للتأطير التلقائي للكاميرات أو القص حسب العرض أو قياس النموذج:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box

scene = Scene(Box(4.0, 6.0, 8.0).to_mesh())
node = scene.root_node.child_nodes[0]

bbox = node.get_bounding_box()
print("minimum :", bbox.minimum)
print("maximum :", bbox.maximum)
print("center  :", bbox.center)
print("size    :", bbox.size)
{{< /highlight >}}

يتضمن استدعاء `get_bounding_box` على `Node` تقييم التحويل الخاص بالعقدة، لذا فإن تحجيم العقدة أو إزاحتها يحرك صندوقها وفقًا لذلك — استدعاؤها على العقدة الجذر للمشهد يعطي نطاق المشهد بأكمله:

{{< highlight "python" >}}
scene_box = scene.root_node.get_bounding_box()
print("scene center:", scene_box.center, ", scene size:", scene_box.size)
{{< /highlight >}}

تكشف بنية `BoundingBox` أيضًا عن `scale` — أكبر قيمة إحداثية مطلقة لأي نقطة محتواة — وعن علم `extent` الذي يبلّغ مما إذا كان الصندوق فارغًا (لا هندسة) أم لانهائيًا.
