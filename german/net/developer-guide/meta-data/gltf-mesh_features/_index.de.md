---
title: "glTF-Mesh-Features-Beispiel"
type: docs
linkTitle: "glTF-Mesh-Features"
description: "Diese Seite zeigt, wie man mit Aspose.3D for .NET eine glTF-Datei mit EXT_mesh_features erstellt."
weight: 10
url: /de/net/gltf-mesh-features/
---

# glTF-Dateien mit EXT_mesh_features erstellen

Dieses Beispiel zeigt, wie man mit der Aspose.3D-API eine glTF-Datei mit der Erweiterung EXT_mesh_features erstellt.

## Codeerklärung

Der folgende C#-Code erzeugt ein Mesh mit Kontrollpunkten und Polygonen, fügt dann den Kontrollpunkten Feature-IDs hinzu, bevor es in eine glTF-Datei speichert:

{{< highlight "csharp" >}}
// This sample will create a glTF file with EXT_mesh_features
// First we create a mesh
var mesh = new Mesh();

// Add control points (vertices) to the mesh
// The first set of four points creates a square in the XY plane at y=1
mesh.ControlPoints.Add(new Vector4(0, 1, 0));  // Point 0
mesh.ControlPoints.Add(new Vector4(2, 1, 0));  // Point 1
mesh.ControlPoints.Add(new Vector4(2, 2, 0));  // Point 2
mesh.ControlPoints.Add(new Vector4(1, 2, 0));  // Point 3

// The second set of four points creates another square in the XY plane at y=0
mesh.ControlPoints.Add(new Vector4(3, 0, 0));  // Point 4
mesh.ControlPoints.Add(new Vector4(4, 0, 0));  // Point 5
mesh.ControlPoints.Add(new Vector4(4, 1, 0));  // Point 6
mesh.ControlPoints.Add(new Vector4(3, 1, 0));  // Point 7

// Create triangular faces (polygons) from the control points
// First square (points 0-3) is divided into two triangles
mesh.CreatePolygon(0, 1, 2);  // Triangle 0-1-2
mesh.CreatePolygon(0, 2, 3);  // Triangle 0-2-3

// Second square (points 4-7) is also divided into two triangles
mesh.CreatePolygon(4, 5, 6);  // Triangle 4-5-6
mesh.CreatePolygon(4, 6, 7);  // Triangle 4-6-7

// Then we create a user data element to store feature IDs
// This will associate feature IDs with control points
var featureId = (VertexElementUserData)mesh.CreateElement(
    VertexElementType.UserData,  // Element type
    MappingMode.ControlPoint,    // Apply to control points
    ReferenceMode.Direct         // Direct mapping (not indexed)
);

// Assign feature IDs to each control point
// First four points get ID 0, next four get ID 1
featureId.Data = new float[] { 0, 0, 0, 0, 1, 1, 1, 1 };

// Set the special attribute name that conforms to EXT_mesh_features specification
// The format _FEATURE_ID_<n> is recognized by the glTF exporter
featureId.Name = "_FEATURE_ID_0";

// Save the mesh to a glTF Binary (GLB) file
// The exporter will automatically generate the EXT_mesh_features extension data
new Scene(mesh).Save("mesh_feature.glb");
{{< /highlight >}}

Die exportierte GLB deklariert in ihrem JSON-Abschnitt `"extensionsUsed" : ["EXT_mesh_features"]` und speichert die Feature-IDs, sodass glTF-kompatible Werkzeuge die Mesh-Geometrie nach Merkmalen gruppieren können.

## Schlüsselkonzepte

### Mesh-Erstellung
- Die Klasse `Mesh` repräsentiert polygonale Mesh-Geometrie
- Kontrollpunkte definieren die Vertices des Meshes
- Die Methode `CreatePolygon` erzeugt Dreiecksflächen zwischen den Kontrollpunkten

### Feature-IDs
- Feature-IDs erlauben die Gruppierung der Geometrie innerhalb eines Meshes
- Implementiert über `VertexElementUserData` mit einer speziellen Namenskonvention
- `_FEATURE_ID_0` kennzeichnet diesen Stream als Feature-ID-Stream
- Mehrere Feature-ID-Streams können mit aufsteigenden Indizes erzeugt werden

### Datenzuweisung
- Feature-IDs werden als Float-Werte gespeichert
- Jedem Kontrollpunkt ist ein entsprechender Feature-ID-Wert zugeordnet
- In diesem Beispiel werden zwei unterschiedliche Feature-IDs verwendet: 0 und 1

### Datei-Export
- Das Speichern als GLB bewahrt alle Merkmale einschließlich EXT_mesh_features
- Aspose.3D behandelt die Erzeugung der Erweiterungsdaten automatisch
- Die resultierende Datei enthält Metadaten über die Mesh-Merkmale

Dieses Beispiel zeigt, wie Aspose.3D glTF-Dateien erstellen kann, die die Erweiterung EXT_mesh_features für eine erweiterte 3D-Datenrepräsentation nutzen.
