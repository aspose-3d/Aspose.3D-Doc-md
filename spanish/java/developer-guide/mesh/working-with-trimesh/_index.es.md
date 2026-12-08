---
title: "Trabajar con TriMesh"
type: docs
weight: 30
url: /es/java/working-with-trimesh/
description: "TriMesh es una malla triangular eficiente en memoria con un diseño de vértices fijo: convierta un Mesh en un TriMesh, lea los vértices o deposítelos en un flujo."
---

# **Trabajar con TriMesh**

Un `Mesh` almacena puntos de control y listas de polígonos — flexible, pero con una contabilidad costosa en asignaciones. `TriMesh` es la alternativa para geometría solo de triángulos: los vértices viven en un **búfer de bytes de diseño fijo** descrito por una `VertexDeclaration`, sin objetos por vértice ni reasignaciones al crecer. Es la estructura adecuada para mallas estáticas grandes y para transmitir geometría por flujo a código de renderizado o de red.

## **Convertir un Mesh en un TriMesh**

`TriMesh.fromMesh` triangulariza la malla de origen en un búfer de vértices plano. Con `useFloat` las posiciones se almacenan como flotantes de 32 bits:

{{< highlight "java" >}}
Mesh srcMesh = new Box().toMesh();
TriMesh tri = TriMesh.fromMesh(srcMesh, true);
System.out.println(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **Leer los vértices**

Los vértices se leen campo por campo. El campo se busca en la `VertexDeclaration` por su semántica:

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

`TriMesh` es inmutable una vez construido — no puede crecer como `Mesh`. Úselo cuando su geometría esté finalizada (normalmente justo antes de exportar o renderizar), y mantenga `Mesh` mientras siga editando la topología.

{{% /alert %}}

## **Reconstruir desde búferes sin procesar**

`writeVerticesTo` y `getIntIndices` exportan los búferes sin procesar de un TriMesh; `TriMesh.fromRawData` reconstruye uno a partir de esos búferes y una declaración de vértices — la vía rápida para transmitir o almacenar en caché geometría sin tocar la clase `Mesh`:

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
