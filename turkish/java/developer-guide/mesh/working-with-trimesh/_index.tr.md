---
title: "TriMesh ile Çalışma"
type: docs
weight: 30
url: /tr/java/working-with-trimesh/
description: "TriMesh, sabit vertex düzenine sahip bellek açısından verimli bir üçgen mesh'tir — bir Mesh'i TriMesh'e dönüştürün, vertex'ları geri okuyun veya bir akışa dökün."
---

# **TriMesh ile Çalışma**

Bir `Mesh`, kontrol noktalarını ve poligon listelerini depolar — esnektir, ancak tahsis açısından maliyetli kayıt tutar. `TriMesh`, yalnızca üçgen geometri için alternatiftir: vertex'lar bir `VertexDeclaration` tarafından tanımlanan **sabit düzenli bayt tamponunda** yaşar; vertex başına nesne yoktur ve büyüme sırasında yeniden tahsis yoktur. Büyük statik mesh'ler ve geometrinin render veya ağ koduna akıtılması için doğru yapıdır.

## **Bir Mesh'i TriMesh'e dönüştürme**

`TriMesh.fromMesh`, kaynak mesh'i düz bir vertex tamponuna üçgenler. `useFloat` ile konumlar 32 bit float olarak saklanır:

{{< highlight "java" >}}
Mesh srcMesh = new Box().toMesh();
TriMesh tri = TriMesh.fromMesh(srcMesh, true);
System.out.println(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **Vertex'ları geri okuma**

Vertex'lar alan alan okunur. Alan, `VertexDeclaration` içinde semantiğine göre aranır:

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

`TriMesh` bir kez oluşturulduğunda değişmezdir — `Mesh` gibi büyüyemez. Geometriniz kesinleştikten sonra kullanın (genellikle dışa aktarma veya render'dan hemen önce) ve topolojiyi düzenlerken `Mesh` ile devam edin.

{{% /alert %}}

## **Ham tamponlardan yeniden inşa etme**

`writeVerticesTo` ve `getIntIndices`, bir TriMesh'in ham tamponlarını dışa aktarır; `TriMesh.fromRawData` ise bu tamponlardan ve bir vertex bildiriminden yeniden inşa eder — `Mesh` sınıfına dokunmadan geometriyi akıtmak veya önbelleklemek için hızlı yol:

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
