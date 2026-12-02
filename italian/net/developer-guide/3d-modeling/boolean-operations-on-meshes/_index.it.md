---
title: Operazioni booleane sulle mesh
type: docs
weight: 20
url: /it/net/boolean-operations-on-meshes/
description: "Aspose.3D for .NET può eseguire operazioni booleane sulle mesh — unione, intersezione e sottrazione — e tagliare le mesh con semi-spazi."
---

{% alert color="primary" %}

Questa funzionalità è supportata dalla versione 25.3 o successiva.

{% /alert %}
# **Operazioni booleane sulle mesh**
Aspose.3D for .NET consente di applicare operazioni booleane alle mesh tramite la classe `BooleanOperator`. I tipi di operazione supportati sono definiti dall'enumerazione `BooleanOperation`:

- `ADD` — unione di due mesh
- `INTERSECT` — il volume condiviso di due mesh
- `SUB` — la prima mesh meno la seconda mesh

Ogni operando di un'operazione booleana può essere un'istanza di `Node`, qualsiasi entità che implementi `IMeshConvertible` (come `Mesh`) o un `HalfSpace`. Per due mesh semplici, il metodo statico `Mesh.DoBoolean` applica l'operazione direttamente, accettando una matrice di trasformazione per ogni operando.

{% alert color="primary" %}

Le operazioni booleane richiedono mesh manifold. È possibile controllare una mesh con il metodo `Mesh.IsManifold()` prima di applicare un'operazione, vedere [validare e ottimizzare le mesh](/3d/it/net/validate-and-optimize-meshes/).

{% /alert %}
# **Unione di due mesh sovrapposte**
Questo esempio di codice calcola l'unione di due mesh di box sovrapposte:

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

# **Tagliare una mesh con un semi-spazio**
Un `HalfSpace` rappresenta uno spazio infinito diviso da un piano, definito dalla sua `Normal` e da una `Position` sul piano. Tagliare una mesh con un semi-spazio conserva la porzione della mesh sul lato positivo del piano — il lato verso cui punta la normale. Usare l'operazione `BooleanOperation.Sub` con un operando `HalfSpace`:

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
