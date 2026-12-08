---
title: "So teilt man ein Mesh mit HalfSpace in Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Erfahren Sie, wie Sie 3D-Meshes mit HalfSpace-Ebenen in Aspose.3D teilen"
url: /de/net/split-mesh-by-halfspace/
weight: 10
---

# Meshes mit HalfSpace in Aspose.3D teilen

Dieses Tutorial zeigt, wie Sie mit Aspose.3D Mesh-Teiloperationen mithilfe von HalfSpace-Ebenen durchführen. Diese Technik ist nützlich, um bestimmte Teile eines 3D-Modells anhand räumlicher Kriterien zu extrahieren.

## HalfSpace-Operationen verstehen

Ein HalfSpace (Halbraum) stellt einen durch eine Ebene geteilten unendlichen Raum dar. In Kombination mit den booleschen Operationen von Aspose.3D können Sie damit die Teile eines Meshes extrahieren, die auf einer Seite der definierten Ebene liegen.

### Schlüsselkonzepte:
- **HalfSpace**: stellt einen durch eine Ebene geteilten unendlichen Raum dar, definiert durch seine `Normal` (Normale) und eine `Position` auf der Ebene
- **Boolesche Operationen**: werden verwendet, um Mesh-Teile relativ zum HalfSpace zu extrahieren
- **Positive Seite**: der Teil des Raums, in den die Ebenennormale zeigt

{{% alert color="primary" %}}

Boolesche Operationen sind ein lizenzpflichtiges Feature — ohne gültige Lizenz löst die Operation eine `TrialException` aus. Siehe [Lizenzierung](https://docs.aspose.com/3d/net/licensing/).

{{% /alert %}}

## Codebeispiel: Ein Mesh mit HalfSpace teilen

Der folgende C#-Code zeigt, wie man ein einfaches Box-Mesh erstellt und mit einer HalfSpace-Ebene teilt:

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

## Codeerklärung

### Namespace-Anforderungen
{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;  // Contains HalfSpace and BooleanOperator classes
using Aspose.ThreeD.Utilities; // Contains Vector3 utilities
{{< /highlight >}}

### Definieren der Schnittebene
1. **HalfSpace-Definition**:
   {{< highlight "csharp" >}}
   HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
   {{< /highlight >}}
   - Der erste Parameter ist die Ebenennormale, `(0, 0, 1)` zeigt in Richtung +Z
   - Der zweite Parameter ist ein Punkt auf der Ebene, die Ebene liegt also bei `z = 0.5`
   - Die positive Seite der Ebene ist der Bereich, wo `z > 0.5` gilt

### Durchführen der Operation
{{< highlight "csharp" >}}
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();
{{< /highlight >}}
- Die Operation `Sub` mit einem `HalfSpace`-Operanden gibt den Teil des Meshes auf der positiven Seite der Ebene zurück
- Nur das behaltene Fragment wird als neues Mesh zurückgegeben, das ursprüngliche Mesh wird nicht verändert

### Speichern des Ergebnisses
{{< highlight "csharp" >}}
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
- Unterstützte Formate sind unter anderem OBJ, STL, FBX und glTF

## Erweiterte Verwendung

### Die andere Seite des Schnitts erhalten
{{< highlight "csharp" >}}
// Flip the plane normal to keep the part below z = 0.5 instead
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, -1), new Vector3(0, 0, 0.5));
{{< /highlight >}}

### Anpassen der Schnittebene
{{< highlight "csharp" >}}
// Different orientation - angled cut at 45 degrees in the XZ plane
HalfSpace halfSpace = new HalfSpace(new Vector3(0.7071, 0, 0.7071), new Vector3(0, 0, 1));
{{< /highlight >}}

Diese Implementierung demonstriert die Kernfunktionalität der Mesh-Teilfähigkeiten von Aspose.3D mithilfe von HalfSpace-Ebenen und ermöglicht die präzise Extraktion von 3D-Geometrie anhand räumlicher Kriterien.
