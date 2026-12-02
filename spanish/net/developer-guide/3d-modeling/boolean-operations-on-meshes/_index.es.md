---
title: Operaciones booleanas en mallas
type: docs
weight: 20
url: /es/net/boolean-operations-on-meshes/
description: "Aspose.3D for .NET puede realizar operaciones booleanas en mallas — unión, intersección y resta — y cortar mallas con semiespacios."
---

{% alert color="primary" %}

Esta función es compatible con la versión 25.3 o superior.

{% /alert %}
# **Operaciones booleanas en mallas**
Aspose.3D for .NET permite aplicar operaciones booleanas a mallas mediante la clase `BooleanOperator`. Los tipos de operación admitidos se definen en la enumeración `BooleanOperation`:

- `ADD` — unión de dos mallas
- `INTERSECT` — el volumen compartido de dos mallas
- `SUB` — la primera malla menos la segunda malla

Cada operando de una operación booleana puede ser una instancia de `Node`, cualquier entidad que implemente `IMeshConvertible` (como `Mesh`) o un `HalfSpace`. Para dos mallas normales, el método estático `Mesh.DoBoolean` aplica la operación directamente, aceptando una matriz de transformación para cada operando.

{% alert color="primary" %}

Las operaciones booleanas requieren mallasvarias manifold. Puede comprobar una malla con el método `Mesh.IsManifold()` antes de aplicar una operación, vea [validar y optimizar mallas](/3d/es/net/validate-and-optimize-meshes/).

{% /alert %}
# **Unión de dos mallas que se solapan**
Este ejemplo de código calcula la unión de dos mallas de caja que se solapan:

{{< highlight "csharp" >}}
// Create two overlapping box meshes
var a = new Box(1, 1, 1).ToMesh();
var b = new Box(1, 1, 1).ToMesh();
// Translate the second box by (0.25, 0, 0) so the two boxes overlap
var transform = new Matrix4(
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    0.25, 0, 0, 1);
// Union of the two boxes
var union = Mesh.DoBoolean(BooleanOperation.Add, a, transform, b, null);
Console.WriteLine("The union mesh has {0} polygons", union.PolygonCount);
{{< /highlight >}}

# **Cortar una malla con un semiespacio**
Un `HalfSpace` representa un espacio infinito dividido por un plano, definido por su `Normal` y una `Position` en el plano. Cortar una malla con un semiespacio conserva la parte de la malla en el lado positivo del plano — el lado hacia el que apunta la normal. Use la operación `BooleanOperation.Sub` con un operando `HalfSpace`:

{{< highlight "csharp" >}}
// Create a scene with a box mesh
var scene = new Scene();
var boxNode = scene.RootNode.CreateChildNode("box", new Box(2, 2, 2).ToMesh());
// Define a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
var halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
// Cut the box, this keeps the part of the box above z = 0.5
var op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh cut = op.ToMesh();
Console.WriteLine("The cut mesh has {0} polygons", cut.PolygonCount);
{{< /highlight >}}
