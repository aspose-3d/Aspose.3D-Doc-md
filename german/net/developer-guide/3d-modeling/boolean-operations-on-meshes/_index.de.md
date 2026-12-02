---
title: Boolesche Operationen auf Meshes
type: docs
weight: 20
url: /de/net/boolean-operations-on-meshes/
description: "Aspose.3D for .NET kann boolesche Operationen auf Meshes ausführen — Vereinigung, Schnitt und Differenz — und Meshes mit Halbräumen schneiden."
---

{% alert color="primary" %}

Diese Funktion wird ab Version 25.3 unterstützt.

{% /alert %}
# **Boolesche Operationen auf Meshes**
Aspose.3D for .NET ermöglicht die Anwendung boolescher Operationen auf Meshes über die Klasse `BooleanOperator`. Die unterstützten Operationsarten werden durch die Enumeration `BooleanOperation` definiert:

- `ADD` — Vereinigung zweier Meshes
- `INTERSECT` — das gemeinsame Volumen zweier Meshes
- `SUB` — das erste Mesh minus das zweite Mesh

Jeder Operand einer booleschen Operation kann eine Instanz von `Node`, eine Entität, die `IMeshConvertible` implementiert (wie `Mesh`), oder ein `HalfSpace` sein. Für zwei einfache Meshes wendet die statische Methode `Mesh.DoBoolean` die Operation direkt an und akzeptiert eine Transformationsmatrix für jeden Operanden.

{% alert color="primary" %}

Boolesche Operationen erfordern Mannigfaltigkeits-Meshes (manifold). Sie können ein Mesh vor der Operation mit der Methode `Mesh.IsManifold()` prüfen, siehe [Meshes validieren und optimieren](/3d/de/net/validate-and-optimize-meshes/).

{% /alert %}
# **Vereinigung zweier überlappender Meshes**
Dieses Codebeispiel berechnet die Vereinigung zweier überlappender Box-Meshes:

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

# **Ein Mesh mit einem Halbraum schneiden**
Ein `HalfSpace` repräsentiert einen unendlichen, durch eine Ebene geteilten Raum, definiert durch seine `Normal` und eine `Position` auf der Ebene. Das Schneiden eines Meshes mit einem Halbraum behält den Teil des Meshes auf der positiven Seite der Ebene — die Seite, in die die Normale zeigt. Verwenden Sie die Operation `BooleanOperation.Sub` mit einem `HalfSpace`-Operanden:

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
