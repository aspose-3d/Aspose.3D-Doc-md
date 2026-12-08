---
title: "Вычисление ограничивающего прямоугольника"
type: docs
weight: 45
url: /ru/java/calculate-bounding-box/
description: "Aspose.3D for Java позволяет вычислять ограничивающий прямоугольник узла или сущности — выровненную по осям область, обрамляющую геометрию; полезно для наведения камер, отсечения и измерения моделей."
---

# **Вычисление ограничивающего прямоугольника**

Ограничивающий прямоугольник (bounding box) — это выровненная по осям область, обрамляющая фрагмент геометрии. Aspose.3D вычисляет его по реальной геометрии сущности с помощью `getBoundingBox`, доступного и у `Entity`, и у `Node` — удобно для автоматического наведения камер, отсечения по виду или измерения модели:

{{< highlight "java" >}}
Scene scene = new Scene(new Box(4, 6, 8).toMesh());
Node node = scene.getRootNode().getChildNodes().get(0);

BoundingBox bbox = node.getBoundingBox();
System.out.println("minimum : " + bbox.getMinimum());
System.out.println("maximum : " + bbox.getMaximum());
System.out.println("center  : " + bbox.getCenter());
System.out.println("size    : " + bbox.getSize());
{{< /highlight >}}

Вызов `getBoundingBox` на `Node` включает оценку собственного преобразования узла, поэтому масштабирование или перенос узла соответственно смещает его прямоугольник — вызов на корневом узле сцены дает область всей сцены:

{{< highlight "java" >}}
BoundingBox sceneBox = scene.getRootNode().getBoundingBox();
System.out.println("scene center: " + sceneBox.getCenter() + ", scene size: " + sceneBox.getSize());
{{< /highlight >}}

Структура `BoundingBox` также раскрывает `scale` — наибольшее абсолютное значение координаты среди содержащихся точек — и флаг `extent`, сообщающий, является ли прямоугольник пустым (нет геометрии) или бесконечным.
