---
title: "glTF mesh-features örneği"
type: docs
linkTitle: "glTF mesh-features"
description: "Bu sayfa, Aspose.3D for .NET ile EXT_mesh_features içeren bir glTF dosyası oluşturmayı gösterir."
weight: 10
url: /tr/net/gltf-mesh-features/
---

# EXT_mesh_features ile glTF dosyaları oluşturma

Bu örnek, Aspose.3D API'sini kullanarak EXT_mesh_features uzantısını içeren bir glTF dosyası oluşturmayı gösterir.

## Kod açıklaması

Aşağıdaki C# kodu, kontrol noktaları ve poligonlarla bir ağ oluşturur, ardından glTF dosyası olarak kaydetmeden önce kontrol noktalarına özellik kimlikleri ekler:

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

Dışa aktarılan GLB, JSON bloğunda `"extensionsUsed" : ["EXT_mesh_features"]` bildirir ve özellik kimliklerini depolar; bu sayede glTF uyumlu araçlar ağ geometrisini özelliğe göre gruplayabilir.

## Temel kavramlar

### Ağ oluşturma
- `Mesh` sınıfı poligon ağ geometrisini temsil eder
- Kontrol noktaları ağın köşelerini tanımlar
- `CreatePolygon` yöntemi kontrol noktaları arasında üçgen yüzeyler oluşturur

### Özellik kimlikleri
- Özellik kimlikleri, bir ağ içindeki geometriyi gruplamayı sağlar
- Özel adlandırma kuralıyla `VertexElementUserData` aracılığıyla uygulanır
- `_FEATURE_ID_0` bunun bir özellik kimliği akışı olduğunu gösterir
- Artan indekslerle birden fazla özellik kimliği akışı oluşturulabilir

### Veri ataması
- Özellik kimlikleri float değerler olarak saklanır
- Her kontrol noktası karşılık gelen bir özellik kimliği değeri alır
- Bu örnekte iki farklı özellik kimliği kullanıyoruz: 0 ve 1

### Dosya dışa aktarma
- GLB formatında kaydetmek, EXT_mesh_features dahil tüm özellikleri korur
- Aspose.3D, uzantı verilerinin üretilmesini otomatik olarak işler
- Ortaya çıkan dosya, ağ özellikleri hakkındaki meta verileri içerir

Bu örnek, Aspose.3D'nin gelişmiş 3B veri temsili için EXT_mesh_features uzantısını kullanan glTF dosyaları oluşturabildiğini gösterir.
