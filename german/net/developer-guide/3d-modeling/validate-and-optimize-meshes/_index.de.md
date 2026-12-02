---
title: Meshes validieren und optimieren
type: docs
weight: 30
url: /de/net/validate-and-optimize-meshes/
description: "Aspose.3D for .NET kann prüfen, ob ein Mesh ein Mannigfaltigkeits-Mesh ist, und die Speichernutzung des Meshes durch Eliminieren doppelter Kontrollpunkte optimieren."
---

# **Prüfen, ob ein Mesh ein Mannigfaltigkeits-Mesh ist**
Ein Mesh ist ein Mannigfaltigkeits-Mesh (manifold), wenn jede Kante von genau zwei Polygonen geteilt wird — das Mesh bildet eine geschlossene, wasserdichte Oberfläche. Mehrere Operationen, z. B. boolesche Operationen, erfordern Mannigfaltigkeits-Meshes als Operanden. Die Methode `Mesh.IsManifold()` prüft dies; das Ergebnis wird nicht zwischengespeichert, jeder Aufruf berechnet es neu:

{{< highlight "csharp" >}}
// Check if a mesh is manifold
var box = new Box(1, 1, 1).ToMesh();
Console.WriteLine("The box mesh is manifold: {0}", box.IsManifold());
{{< /highlight >}}

# **Die Speichernutzung des Meshes optimieren**
Echte Modelle, die aus CAD- oder DCC-Werkzeugen exportiert wurden, enthalten oft doppelte Kontrollpunkte — identische Vertexpositionen, die mehrfach gespeichert sind. Die Methode `Mesh.Optimize()` eliminiert doppelte Kontrollpunkte und reduziert so die Speichernutzung des Meshes:

{{< highlight "csharp" >}}
var box = new Box(1, 1, 1).ToMesh();
// Eliminate duplicated control points to reduce memory usage
var optimized = box.Optimize(true);
Console.WriteLine("The optimized mesh is manifold: {0}", optimized.IsManifold());

// Fine-tune the tolerances used when comparing control points
var fineTuned = box.Optimize(true, 1e-8f, 1e-9f, 1e-8f);
Console.WriteLine("Control points: {0}", fineTuned.ControlPoints.Count);
{{< /highlight >}}

Die Überladung mit vier Parametern erlaubt die Angabe der Toleranzen für den Vergleich von Kontrollpunkten, Normalen und UV-Koordinaten — Vertexen, die näher als die Toleranz liegen, gelten als identisch und werden zusammengeführt.
