---
title: "Вычисление ограничивающего прямоугольника"
type: docs
weight: 30
url: /ru/python-net/calculate-bounding-box/
description: "Aspose.3D for Python via .NET позволяет вычислять ограничивающий прямоугольник узла или сущности — выровненную по осям область, обрамляющую геометрию; полезно для наведения камер, отсечения и измерения моделей."
---

# **Вычисление ограничивающего прямоугольника**

Ограничивающий прямоугольник (bounding box) — это выровненная по осям область, обрамляющая фрагмент геометрии. Aspose.3D вычисляет его по реальной геометрии сущности с помощью `get_bounding_box`, доступного и у сущностей, и у узлов — удобно для автоматического наведения камер, отсечения по виду или измерения модели:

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

Вызов `get_bounding_box` на `Node` включает оценку собственного преобразования узла, поэтому масштабирование или перенос узла соответственно смещает его прямоугольник — вызов на корневом узле сцены дает область всей сцены:

{{< highlight "python" >}}
scene_box = scene.root_node.get_bounding_box()
print("scene center:", scene_box.center, ", scene size:", scene_box.size)
{{< /highlight >}}

Структура `BoundingBox` также раскрывает `scale` — наибольшее абсолютное значение координаты среди содержащихся точек — и флаг `extent`, сообщающий, является ли прямоугольник пустым (нет геометрии) или бесконечным.
