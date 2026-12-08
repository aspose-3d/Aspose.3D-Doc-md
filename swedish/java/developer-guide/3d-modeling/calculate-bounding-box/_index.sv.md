---
title: "Beräkna en bounding box"
type: docs
weight: 45
url: /sv/java/calculate-bounding-box/
description: "Aspose.3D for Java låter dig beräkna bounding box för en nod eller en entitet – den axelparallella utsträckning som ramar in geometrin; användbart för kamerainramning, culling och mätning av modeller."
---

# **Beräkna en bounding box**

En bounding box är den axelparallella utsträckning som ramar in en bit geometri. Aspose.3D beräknar den från entitetens verkliga geometri med `getBoundingBox`, exponerat av både `Entity` och `Node` — praktiskt för automatisk kamerainramning, vy-culling eller mätning av en modell:

{{< highlight "java" >}}
Scene scene = new Scene(new Box(4, 6, 8).toMesh());
Node node = scene.getRootNode().getChildNodes().get(0);

BoundingBox bbox = node.getBoundingBox();
System.out.println("minimum : " + bbox.getMinimum());
System.out.println("maximum : " + bbox.getMaximum());
System.out.println("center  : " + bbox.getCenter());
System.out.println("size    : " + bbox.getSize());
{{< /highlight >}}

Anrop av `getBoundingBox` på en `Node` inkluderar utvärderingen av nodens egen transformation, så skalning eller förflyttning av en nod flyttar dess box i motsvarande grad — anrop på scenens rotnod ger hela scenens utsträckning:

{{< highlight "java" >}}
BoundingBox sceneBox = scene.getRootNode().getBoundingBox();
System.out.println("scene center: " + sceneBox.getCenter() + ", scene size: " + sceneBox.getSize());
{{< /highlight >}}

Strukturen `BoundingBox` exponerar också `scale` — det största absoluta koordinatvärdet för någon innesluten punkt — och flaggan `extent`, som rapporterar om boxen är null (ingen geometri) eller oändlig.
