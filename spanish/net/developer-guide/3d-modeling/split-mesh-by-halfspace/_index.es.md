---
title: "Cómo dividir una malla por HalfSpace en Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Aprenda a dividir mallas 3D usando planos HalfSpace en Aspose.3D"
url: /es/net/split-mesh-by-halfspace/
weight: 10
---

# Dividir mallas por HalfSpace en Aspose.3D

Este tutorial demuestra cómo usar Aspose.3D para realizar operaciones de división de mallas mediante planos HalfSpace. Esta técnica es útil para extraer porciones específicas de un modelo 3D según criterios espaciales.

## Comprensión de las operaciones HalfSpace

Un HalfSpace (semiespacio) representa un espacio infinito dividido por un plano. Combinado con las operaciones booleanas de Aspose.3D, permite extraer las porciones de una malla que se encuentran en uno de los lados del plano definido.

### Conceptos clave:
- **HalfSpace**: representa un espacio infinito dividido por un plano, definido por su `Normal` (normal) y una `Position` en el plano
- **Operaciones booleanas**: se usan para extraer porciones de la malla respecto al HalfSpace
- **Lado positivo**: la porción del espacio hacia donde apunta la normal del plano

{{% alert color="primary" %}}

Las operaciones booleanas son una característica con licencia: sin una licencia válida la operación lanza una `TrialException`. Vea [Licencias](https://docs.aspose.com/3d/net/licensing/).

{{% /alert %}}

## Ejemplo de código: dividir una malla con HalfSpace

El siguiente código C# demuestra cómo crear una malla de caja simple y dividirla usando un plano HalfSpace:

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

## Explicación del código

### Requisitos de espacios de nombres
{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;  // Contains HalfSpace and BooleanOperator classes
using Aspose.ThreeD.Utilities; // Contains Vector3 utilities
{{< /highlight >}}

### Definición del plano de corte
1. **Definición del HalfSpace**:
   {{< highlight "csharp" >}}
   HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
   {{< /highlight >}}
   - El primer parámetro es la normal del plano, `(0, 0, 1)` apunta hacia +Z
   - El segundo parámetro es un punto del plano, por lo que el plano es `z = 0.5`
   - El lado positivo del plano es la región donde `z > 0.5`

### Realización de la operación
{{< highlight "csharp" >}}
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();
{{< /highlight >}}
- La operación `Sub` con un operando `HalfSpace` devuelve la porción de la malla en el lado positivo del plano
- Solo el fragmento conservado se devuelve como una malla nueva, la malla original no se modifica

### Guardado del resultado
{{< highlight "csharp" >}}
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
- Los formatos compatibles incluyen OBJ, STL, FBX, glTF y más

## Uso avanzado

### Obtener el otro lado del corte
{{< highlight "csharp" >}}
// Flip the plane normal to keep the part below z = 0.5 instead
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, -1), new Vector3(0, 0, 0.5));
{{< /highlight >}}

### Ajuste del plano de corte
{{< highlight "csharp" >}}
// Different orientation - angled cut at 45 degrees in the XZ plane
HalfSpace halfSpace = new HalfSpace(new Vector3(0.7071, 0, 0.7071), new Vector3(0, 0, 1));
{{< /highlight >}}

Esta implementación demuestra la funcionalidad principal de las capacidades de división de mallas de Aspose.3D mediante planos HalfSpace, permitiendo la extracción precisa de geometría 3D según criterios espaciales.
