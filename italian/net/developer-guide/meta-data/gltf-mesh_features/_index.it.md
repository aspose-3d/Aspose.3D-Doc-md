---
title: "Esempio mesh-features glTF"
type: docs
linkTitle: "Mesh-features glTF"
description: "Questa pagina mostra come creare un file glTF con EXT_mesh_features usando Aspose.3D for .NET."
weight: 10
url: /it/net/gltf-mesh-features/
---

# Creare file glTF con EXT_mesh_features

Questo esempio mostra come creare un file glTF con l'estensione EXT_mesh_features usando l'API Aspose.3D.

## Spiegazione del codice

Il seguente codice C# crea una mesh con punti di controllo e poligoni, poi aggiunge ID di caratteristiche ai punti di controllo prima di salvare in un file glTF:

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

Il GLB esportato dichiara nel suo blocco JSON `"extensionsUsed" : ["EXT_mesh_features"]` e memorizza gli ID di caratteristiche, permettendo agli strumenti compatibili glTF di raggruppare la geometria della mesh per caratteristica.

## Concetti chiave

### Creazione della mesh
- La classe `Mesh` rappresenta la geometria di un mesh poligonale
- I punti di controllo definiscono i vertici della mesh
- Il metodo `CreatePolygon` crea facce triangolari tra i punti di controllo

### ID di caratteristiche
- Gli ID di caratteristiche permettono di raggruppare la geometria all'interno di una mesh
- Implementati tramite `VertexElementUserData` con una convenzione di denominazione speciale
- `_FEATURE_ID_0` indica che questo è uno stream di ID di caratteristiche
- Più stream di ID possono essere creati con indici crescenti

### Assegnazione dei dati
- Gli ID di caratteristiche sono memorizzati come valori float
- A ogni punto di controllo corrisponde un valore di ID caratteristica
- In questo esempio usiamo due ID distinti: 0 e 1

### Export del file
- Il salvataggio in formato GLB preserva tutte le caratteristiche, incluso EXT_mesh_features
- Aspose.3D gestisce automaticamente la generazione dei dati dell'estensione
- Il file risultante contiene metadati sulle caratteristiche della mesh

Questo esempio mostra come Aspose.3D possa creare file glTF che usano l'estensione EXT_mesh_features per una rappresentazione avanzata dei dati 3D.
