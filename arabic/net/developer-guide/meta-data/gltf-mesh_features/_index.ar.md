---
title: "مثال mesh-features لـ glTF"
type: docs
linkTitle: "Mesh-features لـ glTF"
description: "توضح هذه الصفحة كيفية إنشاء ملف glTF مع EXT_mesh_features باستخدام Aspose.3D for .NET."
weight: 10
url: /ar/net/gltf-mesh-features/
---

# إنشاء ملفات glTF مع EXT_mesh_features

يوضح هذا النموذج كيفية إنشاء ملف glTF مع امتداد EXT_mesh_features باستخدام واجهة برمجة Aspose.3D.

## شرح الكود

ينشئ كود C# التالي شبكة بنقاط تحقق ومضلعات، ثم يضيف معرفات الميزات إلى نقاط التحقق قبل الحفظ في ملف glTF:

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

يعلن ملف GLB المصدَّر في كتلة JSON الخاصة به `"extensionsUsed" : ["EXT_mesh_features"]` ويخزن معرفات الميزات، مما يتيح للأدوات الداعمة لـ glTF تجميع هندسة الشبكة حسب الميزة.

## المفاهيم الأساسية

### إنشاء الشبكة
- يمثل الصف `Mesh` هندسة شبكة مضلعة
- نقاط التحقق تحدد رؤوس الشبكة
- ينشئ الأسلوب `CreatePolygon` وجوه مثلثية بين نقاط التحقق

### معرفات الميزات
- تتيح معرفات الميزات تجميع الهندسة داخل الشبكة
- تُنفَّذ عبر `VertexElementUserData` مع اتفاقية تسمية خاصة
- `_FEATURE_ID_0` يشير إلى أن هذا تدفق معرفات ميزات
- يمكن إنشاء تدفقات متعددة بفهارس متزايدة

### إسناد البيانات
- تُخزَّن معرفات الميزات كقيم float
- لكل نقطة تحقق قيمة معرف ميزة مقابلة
- في هذا المثال نستخدم معرفي ميزتين مختلفين: 0 و 1

### تصدير الملف
- الحفظ بصيغة GLB يحفظ كل الميزات بما في ذلك EXT_mesh_features
- يتعامل Aspose.3D تلقائياً مع توليد بيانات الامتداد
- الملف الناتج يحتوي بيانات وصفية عن ميزات الشبكة

يوضح هذا المثال كيف يمكن لـ Aspose.3D إنشاء ملفات glTF تستخدم امتداد EXT_mesh_features لتمثيل بيانات ثلاثية الأبعاد متقدم.
