---
title: العمل مع TriMesh
type: docs
weight: 60
url: /ar/net/working-with-trimesh/
description: "TriMesh هو شبكة مثلثات فعالة من حيث الذاكرة بتخطيط رؤوس ثابت — حوِّل Mesh إلى TriMesh، وعرِّف إعلان رؤوسك الخاص، واقرأ الرؤوس مرة أخرى أو أفرغها في تدفق."
---

# **العمل مع TriMesh**

يخزّن `Mesh` نقاط التحكم وقوائم المضلعات — مرن لكنه مكلف من حيث التخصيصات. `TriMesh` هو البديل للهندسة المثلثية البحتة: الرؤوس تسكن في **مخزن بايتات بتخطيط ثابت** يوصفه `VertexDeclaration`، بلا كائنات لكل رأس ولا إعادة تخصيص عند النمو. إنه الخيار الصحيح للشبكات الثابتة الكبيرة ولبث الهندسة إلى كود التصيير أو الشبكات.

## **تحويل Mesh إلى TriMesh**

يثلّث `TriMesh.FromMesh` الشبكة المصدر في مخزن رؤوس مسطّح. مع `useFloat` تُخزَّن المواضع كأعداد عائمة 32-بت:

{{< highlight "csharp" >}}
Mesh srcMesh = new Box().ToMesh();
TriMesh tri = TriMesh.FromMesh(srcMesh, true);
Console.WriteLine("{0} vertices, {1} indices, {2} bytes per vertex",
    tri.VerticesCount, tri.IndicesCount, tri.VerticesSizeInBytes);
{{< /highlight >}}

## **قراءة الرؤوس مرة أخرى**

تُقرأ الرؤوس حقلاً بحقل. يُبحث الحقل في `VertexDeclaration` حسب دلالته:

{{< highlight "csharp" >}}
using System.Linq;
using Aspose.ThreeD.Utilities;

foreach (var vtx in tri)
{
    var position = vtx.ReadVector4(
        tri.VertexDeclaration.First(f => f.Semantic == VertexFieldSemantic.Position));
    Console.WriteLine("vertex at {0}", position);
    break; // read the first vertex only in this example
}

// or dump the raw vertex buffer into any stream
using (var ms = new System.IO.MemoryStream())
{
    tri.WriteVerticesTo(ms);
    Console.WriteLine("{0} raw bytes", ms.Length);
}
{{< /highlight >}}

## **تعريف تخطيط رؤوسك الخاص**

يمكن بناء `VertexDeclaration` يدوياً عبر `AddField` أو تصريحياً من `struct` في C# تحمل حقوله الخاصية `SemanticAttribute`. الإعلان القائم على البنية يعمل مع `TriMesh<T>` العام الذي يعيد الرؤوس بقيم مطابقة للنوع:

{{< highlight "csharp" >}}
using Aspose.ThreeD.Entities;
using Aspose.ThreeD.Utilities;

var mesh = new Box().ToMesh();

// TriMesh<T> derives the vertex declaration from the struct's fields
TriMesh<MyVertex> typed = TriMesh<MyVertex>.FromMesh(mesh);
Console.WriteLine("{0} fields, declaration size {1} bytes",
    typed.VertexDeclaration.Count, typed.VertexDeclaration.Size);

MyVertex[] vertices = typed.VerticesToTypedArray();
Console.WriteLine("first vertex position: {0}", vertices[0].position);

struct MyVertex
{
    [SemanticAttribute(VertexFieldSemantic.Position)]
    public FVector3 position;
    [SemanticAttribute(VertexFieldSemantic.Normal)]
    public FVector3 normal;
}
{{< /highlight >}}

{{% alert color="primary" %}}

`TriMesh` غير قابل للتغيير بعد البناء — لا يمكنه النمو مثل `Mesh`. استخدمه بعد اكتمال هندستك (عادةً قبل التصدير أو التصيير مباشرة)، وأبقِ `Mesh` ما دمت ما تزال تعدل الطوبولوجيا.

{{% /alert %}}

## **إعادة البناء من المخازن الخام**

تُصدِّر `WriteVerticesTo` و `IndicesToArray` مخازن TriMesh الخام؛ ويعيد `TriMesh.FromRawData` بناءها من تلك المخازن وإعلان الرؤوس — المسار السريع لبث الهندسة أو تخزينها مؤقتاً دون لمس الصف `Mesh`:

{{< highlight "csharp" >}}
// Tessellate a box into a TriMesh
var tri = TriMesh.FromMesh(new Box().ToMesh(), true);

// Export the raw vertex and index buffers
byte[] vertices;
using (var ms = new System.IO.MemoryStream())
{
    tri.WriteVerticesTo(ms);
    vertices = ms.ToArray();
}
tri.IndicesToArray(out int[] indices);
Console.WriteLine("raw buffers: {0} vertex bytes, {1} indices", vertices.Length, indices.Length);

// Rebuild the TriMesh from the raw buffers, using the same vertex declaration
var rebuilt = TriMesh.FromRawData(tri.VertexDeclaration, vertices, indices, false);
Console.WriteLine("rebuilt: {0} vertices, {1} indices", rebuilt.VerticesCount, rebuilt.IndicesCount);
// rebuilt: 24 vertices, 36 indices

// The rebuilt mesh is a full entity - it saves like any other
new Scene(rebuilt).Save("rebuilt.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
