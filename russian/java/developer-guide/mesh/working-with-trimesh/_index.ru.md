---
title: "Работа с TriMesh"
type: docs
weight: 30
url: /ru/java/working-with-trimesh/
description: "TriMesh — это эффективный по памяти треугольный меш с фиксированной компоновкой вершин: преобразуйте Mesh в TriMesh, читайте вершины обратно или выгружайте их в поток."
---

# **Работа с TriMesh**

`Mesh` хранит контрольные точки и список полигонов — гибко, но с затратной по памяти бухгалтерией. `TriMesh` — альтернатива для чисто треугольной геометрии: вершины живут в **байтовом буфере с фиксированной компоновкой**, описываемом `VertexDeclaration`, без по-вершинных объектов и без перераспределения при росте. Это правильная структура для больших статических мешей и для потоковой передачи геометрии в код рендеринга или сети.

## **Преобразование Mesh в TriMesh**

`TriMesh.fromMesh` триангулирует исходный меш в плоский вершинный буфер. С `useFloat` позиции хранятся как 32-битные числа с плавающей запятой:

{{< highlight "java" >}}
Mesh srcMesh = new Box().toMesh();
TriMesh tri = TriMesh.fromMesh(srcMesh, true);
System.out.println(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **Чтение вершин обратно**

Вершины читаются поле за полем. Поле ищется в `VertexDeclaration` по его семантике:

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

`TriMesh` неизменяем после построения — он не может расти, как `Mesh`. Используйте его, когда геометрия finalized (обычно непосредственно перед экспортом или рендерингом), и оставайтесь с `Mesh`, пока редактируете топологию.

{{% /alert %}}

## **Перестроение из необработанных буферов**

`writeVerticesTo` и `getIntIndices` экспортируют необработанные буферы TriMesh; `TriMesh.fromRawData` восстанавливает его из этих буферов и объявления вершин — быстрый путь для потоковой передачи или кэширования геометрии без обращения к классу `Mesh`:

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
