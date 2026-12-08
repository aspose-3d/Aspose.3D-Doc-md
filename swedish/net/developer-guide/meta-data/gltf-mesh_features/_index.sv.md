---
title: "Exempel mesh-features glTF"
type: docs
linkTitle: "Mesh-features glTF"
description: "Denna sida visar hur man skapar en glTF-fil med EXT_mesh_features med Aspose.3D for .NET."
weight: 10
url: /sv/net/gltf-mesh-features/
---

# Skapa glTF-filer med EXT_mesh_features

Detta exempel visar hur man skapar en glTF-fil med tillägget EXT_mesh_features med Aspose.3D-API:et.

## Kodförklaring

Följande C#-kod skapar ett mesh med kontrollpunkter och polygoner, lägger sedan till funktions-ID:n till kontrollpunkterna innan den sparar till en glTF-fil:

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

Den exporterade GLB:n deklarerar i sitt JSON-avsnitt `"extensionsUsed" : ["EXT_mesh_features"]` och lagrar funktions-ID:n, vilket låter glTF-kompatibla verktyg gruppera meshens geometri efter funktion.

## Nyckelkoncept

### Mesh-skapande
- Klassen `Mesh` representerar polygonal meshgeometri
- Kontrollpunkter definierar meshens hörn
- Metoden `CreatePolygon` skapar triangulära ytor mellan kontrollpunkterna

### Funktions-ID:n
- Funktions-ID:n möjliggör gruppering av geometri inom ett mesh
- Implementerade via `VertexElementUserData` med en speciell namnkonvention
- `_FEATURE_ID_0` indikerar att detta är en funktions-ID-ström
- Flera funktions-ID-strömmar kan skapas med ökande index

### Datatilldelning
- Funktions-ID:n lagras som float-värden
- Varje kontrollpunkt får ett motsvarande funktions-ID-värde
- I detta exempel använder vi två olika funktions-ID:n: 0 och 1

### Filexport
- Att spara som GLB bevarar alla funktioner inklusive EXT_mesh_features
- Aspose.3D hanterar genereringen av utökningsdata automatiskt
- Den resulterande filen innehåller metadata om meshens funktioner

Detta exempel visar hur Aspose.3D kan skapa glTF-filer som använder tillägget EXT_mesh_features för avancerad 3D-datarepresentation.
