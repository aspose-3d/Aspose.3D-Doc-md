---
title: "Calcolare un bounding box"
type: docs
weight: 45
url: /it/java/calculate-bounding-box/
description: "Aspose.3D for Java consente di calcolare il bounding box di un nodo o di un'entità — l'estensione allineata agli assi che incornicia la geometria; utile per inquadrare le camere, il culling e la misurazione dei modelli."
---

# **Calcolare un bounding box**

Un bounding box è l'estensione allineata agli assi che incornicia un pezzo di geometria. Aspose.3D lo calcola dalla geometria reale dell'entità con `getBoundingBox`, esposto sia da `Entity` che da `Node` — utile per inquadrare automaticamente le camere, il culling della vista o misurare un modello:

{{< highlight "java" >}}
Scene scene = new Scene(new Box(4, 6, 8).toMesh());
Node node = scene.getRootNode().getChildNodes().get(0);

BoundingBox bbox = node.getBoundingBox();
System.out.println("minimum : " + bbox.getMinimum());
System.out.println("maximum : " + bbox.getMaximum());
System.out.println("center  : " + bbox.getCenter());
System.out.println("size    : " + bbox.getSize());
{{< /highlight >}}

La chiamata di `getBoundingBox` su un `Node` include la valutazione della trasformazione propria del nodo, quindi scalare o traslare un nodo sposta di conseguenza il suo box — chiamarla sul nodo radice della scena fornisce l'estensione dell'intera scena:

{{< highlight "java" >}}
BoundingBox sceneBox = scene.getRootNode().getBoundingBox();
System.out.println("scene center: " + sceneBox.getCenter() + ", scene size: " + sceneBox.getSize());
{{< /highlight >}}

La struttura `BoundingBox` espone anche `scale` — il più grande valore assoluto di coordinata tra i punti contenuti — e il flag `extent`, che riporta se il box è nullo (nessuna geometria) o infinito.
