---
title: "Как разделить меш по полупространству в Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Узнайте, как разделять 3D-меши с помощью плоскостей HalfSpace в Aspose.3D"
url: /ru/net/split-mesh-by-halfspace/
weight: 10
---

# Разделение мешей по полупространству в Aspose.3D

Это руководство демонстрирует, как использовать Aspose.3D для выполнения операций разделения мешей с помощью плоскостей HalfSpace. Эта техника полезна для извлечения определённых частей 3D-модели по пространственным критериям.

## Понимание операций HalfSpace

HalfSpace (полупространство) представляет бесконечное пространство, разделённое плоскостью. В сочетании с булевыми операциями Aspose.3D это позволяет извлекать части меша, находящиеся по одну сторону от заданной плоскости.

### Ключевые понятия:
- **HalfSpace**: представляет бесконечное пространство, разделённое плоскостью; определяется `Normal` (нормалью) и точкой `Position` на плоскости
- **Булевы операции**: используются для извлечения частей меша относительно HalfSpace
- **Положительная сторона**: часть пространства, куда указывает нормаль плоскости

{{% alert color="primary" %}}

Булевы операции — лицензируемая функция: без действующей лицензии операция выбрасывает `TrialException`. См. [Лицензирование](https://docs.aspose.com/3d/net/licensing/).

{{% /alert %}}

## Пример кода: разделение меша с помощью HalfSpace

Следующий код на C# демонстрирует, как создать простой меш-коробку и разделить его плоскостью HalfSpace:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;
using Aspose.ThreeD.Utilities;

// Create a new 3D scene
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).ToMesh();
Node boxNode = scene.RootNode.CreateChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane — the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();

// Add the result to the scene and save
scene.RootNode.CreateChildNode("SplitResult", splitResult);
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);

Console.WriteLine("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

## Объяснение кода

### Требования к пространствам имён
{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;  // Contains HalfSpace and BooleanOperator classes
using Aspose.ThreeD.Utilities; // Contains Vector3 utilities
{{< /highlight >}}

### Определение секущей плоскости
1. **Определение HalfSpace**:
   {{< highlight "csharp" >}}
   HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
   {{< /highlight >}}
   - Первый параметр — нормаль плоскости, `(0, 0, 1)` указывает в направлении +Z
   - Второй параметр — точка на плоскости, поэтому плоскость задается как `z = 0.5`
   - Положительная сторона плоскости — область, где `z > 0.5`

### Выполнение операции
{{< highlight "csharp" >}}
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();
{{< /highlight >}}
- Операция `Sub` с операндом `HalfSpace` возвращает часть меша, находящуюся на положительной стороне плоскости
- Возвращается только сохранённый фрагмент в виде нового меша, исходный меш не изменяется

### Сохранение результата
{{< highlight "csharp" >}}
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
- Поддерживаемые форматы включают OBJ, STL, FBX, glTF и другие

## Расширенное использование

### Получение другой стороны разреза
{{< highlight "csharp" >}}
// Flip the plane normal to keep the part below z = 0.5 instead
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, -1), new Vector3(0, 0, 0.5));
{{< /highlight >}}

### Настройка секущей плоскости
{{< highlight "csharp" >}}
// Different orientation - angled cut at 45 degrees in the XZ plane
HalfSpace halfSpace = new HalfSpace(new Vector3(0.7071, 0, 0.7071), new Vector3(0, 0, 1));
{{< /highlight >}}

Эта реализация демонстрирует ключевую функциональность возможностей разделения мешей Aspose.3D с помощью плоскостей HalfSpace, позволяющую точно извлекать 3D-геометрию по пространственным критериям.
