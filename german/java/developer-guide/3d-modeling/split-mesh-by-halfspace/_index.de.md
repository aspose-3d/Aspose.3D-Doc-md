---
title: "So teilt man ein Mesh mit HalfSpace in Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Erfahren Sie, wie Sie 3D-Meshes mit HalfSpace-Ebenen in Aspose.3D teilen"
url: /de/java/split-mesh-by-halfspace/
weight: 10
---

# Meshes mit HalfSpace in Aspose.3D teilen

Dieses Tutorial zeigt, wie Sie mit Aspose.3D Mesh-Teiloperationen mithilfe von HalfSpace-Ebenen durchführen. Diese Technik ist nützlich, um bestimmte Teile eines 3D-Modells anhand räumlicher Kriterien zu extrahieren.

## HalfSpace-Operationen verstehen

Ein HalfSpace (Halbraum) stellt einen durch eine Ebene geteilten unendlichen Raum dar. In Kombination mit den booleschen Operationen von Aspose.3D können Sie damit die Teile eines Meshes extrahieren, die auf einer Seite der definierten Ebene liegen.

### Schlüsselkonzepte:
- **HalfSpace**: stellt einen durch eine Ebene geteilten unendlichen Raum dar, definiert durch seine `normal` (Normale) und eine `position` auf der Ebene
- **Boolesche Operationen**: werden verwendet, um Mesh-Teile relativ zum HalfSpace zu extrahieren
- **Positive Seite**: der Teil des Raums, in den die Ebenennormale zeigt

{{% alert color="primary" %}}

Boolesche Operationen sind ein lizenzpflichtiges Feature — ohne gültige Lizenz löst die Operation eine `TrialException` aus. Siehe [Lizenzierung](https://docs.aspose.com/3d/java/licensing/).

{{% /alert %}}

## Codebeispiel: Ein Mesh mit HalfSpace teilen

Der folgende Code zeigt, wie man ein einfaches Box-Mesh erstellt und mit einer HalfSpace-Ebene teilt:

{{< highlight "java" >}}
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).toMesh();
Node boxNode = scene.getRootNode().createChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace();
halfSpace.setNormal(new Vector3(0, 0, 1));
halfSpace.setPosition(new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane - the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.setOperator(BooleanOperation.SUB);
op.setFirst(BooleanOperand.of(boxNode));
op.setSecond(BooleanOperand.of(halfSpace));
Mesh splitResult = op.toMesh();

// Add the result to the scene and save
scene.getRootNode().createChildNode("SplitResult", splitResult);
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONTOBJ);

System.out.println("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

### Definieren der Schnittebene
- Die Ebenennormale `(0, 0, 1)` zeigt in Richtung +Z
- Die Position ist ein Punkt auf der Ebene, die Ebene liegt also bei `z = 0.5`
- Die positive Seite der Ebene ist der Bereich, wo `z > 0.5` gilt

### Durchführen der Operation
- Die Operation `SUB` mit einem `HalfSpace`-Operanden gibt den Teil des Meshes auf der positiven Seite der Ebene zurück
- Nur das behaltene Fragment wird als neues Mesh zurückgegeben, das ursprüngliche Mesh wird nicht verändert

### Speichern des Ergebnisses
- Unterstützte Formate sind unter anderem OBJ, STL, FBX und glTF

## Erweiterte Verwendung

### Die andere Seite des Schnitts erhalten

Kippen Sie die Ebenennormale, um stattdessen den Teil unterhalb von `z = 0.5` zu behalten:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0, 0, -1));
{{< /highlight >}}

### Anpassen der Schnittebene

Eine andere Ausrichtung — ein 45-Grad-Schrägschnitt in der XZ-Ebene:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0.7071, 0, 0.7071));
halfSpace.setPosition(new Vector3(0, 0, 1));
{{< /highlight >}}

Diese Implementierung demonstriert die Kernfunktionalität der Mesh-Teilfähigkeiten von Aspose.3D mithilfe von HalfSpace-Ebenen und ermöglicht die präzise Extraktion von 3D-Geometrie anhand räumlicher Kriterien.
