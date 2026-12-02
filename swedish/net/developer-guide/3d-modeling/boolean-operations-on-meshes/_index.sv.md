---
title: Booleska operationer på mesh
type: docs
weight: 20
url: /sv/net/boolean-operations-on-meshes/
description: "Aspose.3D for .NET kan utföra booleska operationer på mesh — union, snitt och differens — och skära mesh med halvrymd."
---

{% alert color="primary" %}

Denna funktion stöds från version 25.3 eller senare.

{% /alert %}
# **Booleska operationer på mesh**
Aspose.3D for .NET låter dig tillämpa booleska operationer på mesh via klassen `BooleanOperator`. De stödda operationstyperna definieras av uppräkningen `BooleanOperation`:

- `ADD` — union av två mesh
- `INTERSECT` — den gemensamma volymen av två mesh
- `SUB` — första mesh minus andra mesh

Varje operand i en boolesk operation kan vara en instans av `Node`, en entitet som implementerar `IMeshConvertible` (som `Mesh`) eller en `HalfSpace`. För två vanliga mesh tillämpar den statiska metoden `Mesh.DoBoolean` operationen direkt och accepterar en transformeringsmatris för varje operand.

{% alert color="primary" %}

Booleska operationer kräver manifold-mesh. Du kan kontrollera ett mesh med metoden `Mesh.IsManifold()` innan du tillämpar en operation, se [validera och optimera mesh](/3d/sv/net/validate-and-optimize-meshes/).

{% /alert %}
# **Union av två överlappande mesh**
Detta kode exempel beräknar unionen av två överlappande box-mesh:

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

# **Skära ett mesh med ett halvrum**
En `HalfSpace` representerar ett oändligt rum delat av ett plan, definierat av dess `Normal` och en `Position` på planet. Att skära ett mesh med ett halvrum behåller delen av meshet på planet's positiva sida — sidan som normalen pekar mot. Använd operationen `BooleanOperation.Sub` med en `HalfSpace`-operand:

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
