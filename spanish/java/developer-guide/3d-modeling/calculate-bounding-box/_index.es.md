---
title: "Calcular un bounding box"
type: docs
weight: 45
url: /es/java/calculate-bounding-box/
description: "Aspose.3D for Java permite calcular el bounding box de un nodo o una entidad — la extensión alineada con los ejes que enmarca la geometría; útil para encuadrar cámaras, culling y medición de modelos."
---

# **Calcular un bounding box**

Un bounding box es la extensión alineada con los ejes que enmarca un fragmento de geometría. Aspose.3D lo calcula a partir de la geometría real de la entidad con `getBoundingBox`, expuesto tanto por `Entity` como por `Node` — útil para encuadrar cámaras automáticamente, culling de vista o medir un modelo:

{{< highlight "java" >}}
Scene scene = new Scene(new Box(4, 6, 8).toMesh());
Node node = scene.getRootNode().getChildNodes().get(0);

BoundingBox bbox = node.getBoundingBox();
System.out.println("minimum : " + bbox.getMinimum());
System.out.println("maximum : " + bbox.getMaximum());
System.out.println("center  : " + bbox.getCenter());
System.out.println("size    : " + bbox.getSize());
{{< /highlight >}}

Llamar a `getBoundingBox` en un `Node` incluye la evaluación de la transformación propia del nodo, por lo que escalar o trasladar un nodo mueve su caja en consecuencia — llamarlo en el nodo raíz de la escena da la extensión de toda la escena:

{{< highlight "java" >}}
BoundingBox sceneBox = scene.getRootNode().getBoundingBox();
System.out.println("scene center: " + sceneBox.getCenter() + ", scene size: " + sceneBox.getSize());
{{< /highlight >}}

La estructura `BoundingBox` también expone `scale` — el mayor valor absoluto de coordenada de cualquier punto contenido — y el indicador `extent`, que informa si la caja es nula (sin geometría) o infinita.
