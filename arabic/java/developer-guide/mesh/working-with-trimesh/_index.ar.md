---
title: "العمل مع TriMesh"
type: docs
weight: 30
url: /ar/java/working-with-trimesh/
description: "TriMesh هو شبكة مثلثات فعالة من حيث الذاكرة بتخطيط رؤوس ثابت — حوّل Mesh إلى TriMesh، واقرأ الرؤوس مرة أخرى أو أفرغها في تدفق."
---

# **العمل مع TriMesh**

يخزّن `Mesh` نقاط التحكم وقوائم المضلعات — مرن، لكن مع كتبَة محاسبية مكلفة في التخصيص. `TriMesh` هو البديل للهندسة المثلثية فقط: الرؤوس تسكن في **مخزن بايتات بتخطيط ثابت** موصوف بواسطة `VertexDeclaration`، دون كائنات لكل رأس ودون إعادة تخصيص عند النمو. إنه الهيكل المناسب للشبكات الثابتة الكبيرة وللبث الهندسة إلى كود الرسم أو الشبكات.

## **تحويل Mesh إلى TriMesh**

يقوم `TriMesh.fromMesh` بتثليث الشبكة المصدر في مخزن رؤوس مسطّح. مع `useFloat` تُخزَّن المواقع كأعداد عائمة 32 بت:

{{< highlight "java" >}}
Mesh srcMesh = new Box().toMesh();
TriMesh tri = TriMesh.fromMesh(srcMesh, true);
System.out.println(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **قراءة الرؤوس مرة أخرى**

تُقرأ الرؤوس حقلاً بحقل. يُبحث عن الحقل في `VertexDeclaration` حسب دلالته:

{{< highlight "java" >}}
VertexField positionField = null;
for (VertexField field : tri.getVertexDeclaration()) {
    if (field.getSemantic() == VertexFieldSemantic.POSITION) {
        positionField = field;
        break;
    }
}

for (var vtx : tri) {
    Vector4 position = vtx.readVector4(positionField);
    System.out.println("vertex at " + position);
    break; // read the first vertex only in this example
}

// or dump the raw vertex buffer into any stream
try (ByteArrayOutputStream out = new ByteArrayOutputStream()) {
    tri.writeVerticesTo(out);
    System.out.println(out.size() + " raw bytes");
}
{{< /highlight >}}

{{% alert color="primary" %}}

`TriMesh` غير قابل للتغيير بمجرد بنائه — لا يمكنه النمو مثل `Mesh`. استخدمه بعد اكتمال الهندسة (عادةً قبل التصدير أو الرسم مباشرة)، وأبقِ `Mesh` أثناء تعديل الطوبولوجيا.

{{% /alert %}}

## **إعادة البناء من المخازن الخام**

`writeVerticesTo` و`getIntIndices` يصدّران المخازن الخام لـ TriMesh؛ و`TriMesh.fromRawData` يعيد بناءه من تلك المخازن مع إعلان رؤوس — المسار السريع لبث الهندسة أو تخزينها مؤقتًا دون لمس الفئة `Mesh`:

{{< highlight "java" >}}
// Tessellate a box into a TriMesh
TriMesh tri = TriMesh.fromMesh(new Box().toMesh(), true);

// Export the raw vertex and index buffers
byte[] vertices;
try (ByteArrayOutputStream ms = new ByteArrayOutputStream()) {
    tri.writeVerticesTo(ms);
    vertices = ms.toByteArray();
}
int[] indices = tri.getIntIndices();
System.out.println(vertices.length + " vertex bytes, " + indices.length + " indices");

// Rebuild the TriMesh from the raw buffers, using the same vertex declaration
TriMesh rebuilt = TriMesh.fromRawData(tri.getVertexDeclaration(), vertices, indices, false);
System.out.println("rebuilt: " + rebuilt.getVerticesCount() + " vertices, " + rebuilt.getIndicesCount() + " indices");
// rebuilt: 24 vertices, 36 indices

// The rebuilt mesh is a full entity - it saves like any other
new Scene(rebuilt).save("rebuilt.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}
