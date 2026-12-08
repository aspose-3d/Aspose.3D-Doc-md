---
title: "Пример mesh-features glTF"
type: docs
linkTitle: "Mesh-features glTF"
description: "Эта страница демонстрирует, как создать glTF-файл с EXT_mesh_features с помощью Aspose.3D for .NET."
weight: 10
url: /ru/net/gltf-mesh-features/
---

# Создание glTF-файлов с EXT_mesh_features

Этот пример демонстрирует, как создать glTF-файл с расширением EXT_mesh_features с помощью API Aspose.3D.

## Пояснение кода

Следующий код C# создаёт меш с контрольными точками и полигонами, затем добавляет идентификаторы признаков к контрольным точкам перед сохранением в glTF-файл:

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

Экспортированный GLB объявляет в своём JSON-куске `"extensionsUsed" : ["EXT_mesh_features"]` и хранит идентификаторы признаков, позволяя glTF-совместимым инструментам группировать геометрию меша по признакам.

## Ключевые понятия

### Создание меша
- Класс `Mesh` представляет полигональную геометрию меша
- Контрольные точки определяют вершины меша
- Метод `CreatePolygon` создаёт треугольные грани между контрольными точками

### Идентификаторы признаков
- Идентификаторы признаков позволяют группировать геометрию внутри меша
- Реализованы через `VertexElementUserData` со специальным соглашением об именовании
- `_FEATURE_ID_0` указывает, что это поток идентификаторов признаков
- Можно создать несколько потоков идентификаторов признаков с возрастающими индексами

### Присвоение данных
- Идентификаторы признаков хранятся как значения float
- Каждой контрольной точке соответствует значение идентификатора признака
- В этом примере используются два различных идентификатора: 0 и 1

### Экспорт файла
- Сохранение в GLB сохраняет все признаки, включая EXT_mesh_features
- Aspose.3D автоматически обрабатывает генерацию расширения
- Результирующий файл содержит метаданные о признаках меша

Этот пример показывает, как Aspose.3D может создавать glTF-файлы, использующие расширение EXT_mesh_features для расширенного представления 3D-данных.
