---
title: "Berechnung einer Bounding-Box"
type: docs
weight: 45
url: /de/java/calculate-bounding-box/
description: "Aspose.3D for Java ermöglicht die Berechnung der Bounding-Box eines Knotens oder einer Entität – die achsenparallele Ausdehnung, die die Geometrie umschließt; nützlich für Kameraausrichtung, Culling und Vermessung von Modellen."
---

# **Berechnung einer Bounding-Box**

Eine Bounding-Box ist die achsenparallele Ausdehnung, die ein Stück Geometrie umschließt. Aspose.3D berechnet sie aus der echten Geometrie der Entität mittels `getBoundingBox`, das sowohl von `Entity` als auch von `Node` bereitgestellt wird — praktisch für automatisches Kamera-Framing, View-Culling oder die Vermessung eines Modells:

{{< highlight "java" >}}
Scene scene = new Scene(new Box(4, 6, 8).toMesh());
Node node = scene.getRootNode().getChildNodes().get(0);

BoundingBox bbox = node.getBoundingBox();
System.out.println("minimum : " + bbox.getMinimum());
System.out.println("maximum : " + bbox.getMaximum());
System.out.println("center  : " + bbox.getCenter());
System.out.println("size    : " + bbox.getSize());
{{< /highlight >}}

Der Aufruf von `getBoundingBox` auf einem `Node` bezieht die Auswertung der eigenen Transformation des Knotens ein: Skalieren oder Verschieben eines Knotens verschiebt daher seine Box entsprechend — der Aufruf auf dem Wurzelknoten der Szene liefert die Ausdehnung der gesamten Szene:

{{< highlight "java" >}}
BoundingBox sceneBox = scene.getRootNode().getBoundingBox();
System.out.println("scene center: " + sceneBox.getCenter() + ", scene size: " + sceneBox.getSize());
{{< /highlight >}}

Die Struktur `BoundingBox` stellt auch `scale` bereit — den absolut größten Koordinatenwert eines enthaltenen Punktes — und das Flag `extent`, das angibt, ob die Box null (keine Geometrie) oder unendlich ist.
