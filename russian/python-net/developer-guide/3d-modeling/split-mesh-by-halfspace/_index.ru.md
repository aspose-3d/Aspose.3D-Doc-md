---
title: "Как разделить меш по полупространству в Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Узнайте, как разделять 3D-меши с помощью плоскостей HalfSpace в Aspose.3D"
url: /ru/python-net/split-mesh-by-halfspace/
weight: 10
---

# Разделение мешей по полупространству в Aspose.3D

Это руководство демонстрирует, как использовать Aspose.3D для выполнения операций разделения мешей с помощью плоскостей HalfSpace. Эта техника полезна для извлечения определённых частей 3D-модели по пространственным критериям.

## Понимание операций HalfSpace

HalfSpace (полупространство) представляет бесконечное пространство, разделённое плоскостью. В сочетании с булевыми операциями Aspose.3D это позволяет извлекать части меша, находящиеся по одну сторону от заданной плоскости.

### Ключевые понятия:
- **HalfSpace**: представляет бесконечное пространство, разделённое плоскостью; определяется `normal` (нормалью) и точкой `position` на плоскости
- **Булевы операции**: используются для извлечения частей меша относительно HalfSpace
- **Положительная сторона**: часть пространства, куда указывает нормаль плоскости

{{% alert color="primary" %}}

Булевы операции — лицензируемая функция: без действующей лицензии операция выбрасывает `TrialException`. См. [Лицензирование](https://docs.aspose.com/3d/python-net/licensing/).

{{% /alert %}}

## Пример кода: разделение меша с помощью HalfSpace

Следующий код демонстрирует, как создать простой меш-коробку и разделить его плоскостью HalfSpace:

{{< highlight "python" >}}
from aspose.threed import License, Scene, FileFormat
from aspose.threed.entities import Box, HalfSpace, BooleanOperation, BooleanOperator, BooleanOperand
from aspose.threed.utilities import Vector3

scene = Scene()

# Create a box mesh
box_mesh = Box(2.0, 2.0, 2.0).to_mesh()
box_node = scene.root_node.create_child_node("Box", box_mesh)

# Create a half space whose plane passes through (0, 0, 0.5)
# and whose normal points to +Z
half_space = HalfSpace(Vector3(0.0, 0.0, 1.0), Vector3(0.0, 0.0, 0.5))

# Cut the box with the half space, this keeps the part of the box
# on the positive side of the plane - the part above z = 0.5
op = BooleanOperator()
op.operator = BooleanOperation.SUB
op.first = BooleanOperand.of(box_node)
op.second = BooleanOperand.of(half_space)
split_result = op.to_mesh()

# Add the result to the scene and save
scene.root_node.create_child_node("SplitResult", split_result)
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONT_OBJ)

print("Mesh split using HalfSpace completed successfully.")
{{< /highlight >}}

### Определение секущей плоскости
- Нормаль плоскости, `(0, 0, 1)`, указывает в направлении +Z
- Позиция — точка на плоскости, поэтому плоскость задается как `z = 0.5`
- Положительная сторона плоскости — область, где `z > 0.5`

### Выполнение операции
- Операция `SUB` с операндом `HalfSpace` возвращает часть меша, находящуюся на положительной стороне плоскости
- Возвращается только сохранённый фрагмент в виде нового меша, исходный меш не изменяется

### Сохранение результата
- Поддерживаемые форматы включают OBJ, STL, FBX, glTF и другие

## Расширенное использование

### Получение другой стороны разреза

Разверните нормаль плоскости, чтобы сохранить часть ниже `z = 0.5`:

{{< highlight "python" >}}
half_space.normal = Vector3(0.0, 0.0, -1.0)
{{< /highlight >}}

### Настройка секущей плоскости

Другая ориентация — наклонный разрез под 45 градусов в плоскости XZ:

{{< highlight "python" >}}
half_space.normal = Vector3(0.7071, 0.0, 0.7071)
half_space.position = Vector3(0.0, 0.0, 1.0)
{{< /highlight >}}

Эта реализация демонстрирует ключевую функциональность возможностей разделения мешей Aspose.3D с помощью плоскостей HalfSpace, позволяющую точно извлекать 3D-геометрию по пространственным критериям.
