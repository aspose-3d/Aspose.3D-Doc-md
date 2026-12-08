---
title: "Cómo dividir una malla por HalfSpace en Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Aprenda a dividir mallas 3D usando planos HalfSpace en Aspose.3D"
url: /es/python-net/split-mesh-by-halfspace/
weight: 10
---

# Dividir mallas por HalfSpace en Aspose.3D

Este tutorial demuestra cómo usar Aspose.3D para realizar operaciones de división de mallas mediante planos HalfSpace. Esta técnica es útil para extraer porciones específicas de un modelo 3D según criterios espaciales.

## Comprensión de las operaciones HalfSpace

Un HalfSpace (semiespacio) representa un espacio infinito dividido por un plano. Combinado con las operaciones booleanas de Aspose.3D, permite extraer las porciones de una malla que se encuentran en uno de los lados del plano definido.

### Conceptos clave:
- **HalfSpace**: representa un espacio infinito dividido por un plano, definido por su `normal` (normal) y una `position` en el plano
- **Operaciones booleanas**: se usan para extraer porciones de la malla respecto al HalfSpace
- **Lado positivo**: la porción del espacio hacia donde apunta la normal del plano

{{% alert color="primary" %}}

Las operaciones booleanas son una característica con licencia: sin una licencia válida la operación lanza una `TrialException`. Vea [Licencias](https://docs.aspose.com/3d/python-net/licensing/).

{{% /alert %}}

## Ejemplo de código: dividir una malla con HalfSpace

El siguiente código demuestra cómo crear una malla de caja simple y dividirla usando un plano HalfSpace:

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

### Definición del plano de corte
- La normal del plano, `(0, 0, 1)`, apunta hacia +Z
- La posición es un punto del plano, por lo que el plano es `z = 0.5`
- El lado positivo del plano es la región donde `z > 0.5`

### Realización de la operación
- La operación `SUB` con un operando `HalfSpace` devuelve la porción de la malla en el lado positivo del plano
- Solo el fragmento conservado se devuelve como una malla nueva, la malla original no se modifica

### Guardado del resultado
- Los formatos compatibles incluyen OBJ, STL, FBX, glTF y más

## Uso avanzado

### Obtener el otro lado del corte

Invierta la normal del plano para conservar la parte por debajo de `z = 0.5` en su lugar:

{{< highlight "python" >}}
half_space.normal = Vector3(0.0, 0.0, -1.0)
{{< /highlight >}}

### Ajuste del plano de corte

Una orientación diferente — un corte inclinado a 45 grados en el plano XZ:

{{< highlight "python" >}}
half_space.normal = Vector3(0.7071, 0.0, 0.7071)
half_space.position = Vector3(0.0, 0.0, 1.0)
{{< /highlight >}}

Esta implementación demuestra la funcionalidad principal de las capacidades de división de mallas de Aspose.3D mediante planos HalfSpace, permitiendo la extracción precisa de geometría 3D según criterios espaciales.
