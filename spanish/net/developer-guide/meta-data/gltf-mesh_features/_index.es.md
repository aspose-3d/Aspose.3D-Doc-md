---
title: "Ejemplo mesh-features glTF"
type: docs
linkTitle: "Mesh-features glTF"
description: "Esta página muestra cómo crear un archivo glTF con EXT_mesh_features usando Aspose.3D for .NET."
weight: 10
url: /es/net/gltf-mesh-features/
---

# Crear archivos glTF con EXT_mesh_features

Este ejemplo demuestra cómo crear un archivo glTF con la extensión EXT_mesh_features usando la API de Aspose.3D.

## Explicación del código

El siguiente código C# crea una malla con puntos de control y polígonos, luego añade IDs de características a los puntos de control antes de guardar en un archivo glTF:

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

El GLB exportado declara en su fragmento JSON `"extensionsUsed" : ["EXT_mesh_features"]` y almacena los IDs de características, permitiendo que las herramientas compatibles con glTF agrupen la geometría de la malla por característica.

## Conceptos clave

### Creación de la malla
- La clase `Mesh` representa la geometría de una malla poligonal
- Los puntos de control definen los vértices de la malla
- El método `CreatePolygon` crea caras triangulares entre los puntos de control

### IDs de características
- Los IDs de características permiten agrupar la geometría dentro de una malla
- Implementados mediante `VertexElementUserData` con una convención de nomenclatura especial
- `_FEATURE_ID_0` indica que este es un flujo de IDs de características
- Se pueden crear múltiples flujos de IDs con índices crecientes

### Asignación de datos
- Los IDs de características se almacenan como valores float
- Cada punto de control recibe un valor de ID de característica correspondiente
- En este ejemplo usamos dos IDs distintos: 0 y 1

### Exportación del archivo
- Guardar en formato GLB preserva todas las características, incluyendo EXT_mesh_features
- Aspose.3D maneja automáticamente la generación de los datos de la extensión
- El archivo resultante contiene metadatos sobre las características de la malla

Este ejemplo demuestra cómo Aspose.3D puede crear archivos glTF que usan la extensión EXT_mesh_features para una representación avanzada de datos 3D.
