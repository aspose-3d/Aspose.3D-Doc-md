---
title: "Exemple mesh-features glTF"
type: docs
linkTitle: "Mesh-features glTF"
description: "Cette page montre comment créer un fichier glTF avec EXT_mesh_features en utilisant Aspose.3D for .NET."
weight: 10
url: /fr/net/gltf-mesh-features/
---

# Créer des fichiers glTF avec EXT_mesh_features

Cet exemple montre comment créer un fichier glTF avec l'extension EXT_mesh_features en utilisant l'API Aspose.3D.

## Explication du code

Le code C# suivant crée un maillage avec points de contrôle et polygones, puis ajoute des identifiants de caractéristiques aux points de contrôle avant d'enregistrer en fichier glTF :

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

Le GLB exporté déclare dans son morceau JSON `"extensionsUsed" : ["EXT_mesh_features"]` et stocke les identifiants de caractéristiques, permettant aux outils compatibles glTF de regrouper la géométrie du maillage par caractéristique.

## Concepts clés

### Création du maillage
- La classe `Mesh` représente une géométrie de maillage polygonal
- Les points de contrôle définissent les sommets du maillage
- La méthode `CreatePolygon` crée des faces triangulaires entre les points de contrôle

### Identifiants de caractéristiques
- Les identifiants de caractéristiques permettent de regrouper la géométrie au sein d'un maillage
- Implémentés via `VertexElementUserData` avec une convention de nommage spéciale
- `_FEATURE_ID_0` indique qu'il s'agit d'un flux d'identifiants de caractéristiques
- Plusieurs flux d'identifiants peuvent être créés avec des indices croissants

### Affectation des données
- Les identifiants de caractéristiques sont stockés en valeurs float
- Chaque point de contrôle reçoit une valeur d'identifiant de caractéristique correspondante
- Dans cet exemple, deux identifiants distincts sont utilisés : 0 et 1

### Export du fichier
- L'enregistrement au format GLB préserve toutes les caractéristiques, y compris EXT_mesh_features
- Aspose.3D gère automatiquement la génération de l'extension
- Le fichier résultant contient des métadonnées sur les caractéristiques du maillage

Cet exemple montre comment Aspose.3D peut créer des fichiers glTF utilisant l'extension EXT_mesh_features pour une représentation 3D avancée des données.
