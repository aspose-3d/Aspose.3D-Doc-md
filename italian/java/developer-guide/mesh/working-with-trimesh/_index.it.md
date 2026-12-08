---
title: "Lavorare con TriMesh"
type: docs
weight: 30
url: /it/java/working-with-trimesh/
description: "TriMesh è un mesh triangolare efficiente in memoria con un layout dei vertici fisso — converte un Mesh in un TriMesh, legge i vertici o li scrive in uno stream."
---

# **Lavorare con TriMesh**

Un `Mesh` memorizza punti di controllo e liste di poligoni — flessibile, ma con una contabilità onerosa in allocazioni. `TriMesh` è l'alternativa per la geometria a soli triangoli: i vertici vivono in un **buffer di byte a layout fisso** descritto da una `VertexDeclaration`, senza oggetti per vertice e senza riallocazioni in crescita. È la struttura giusta per mesh statiche grandi e per lo streaming della geometria verso codice di rendering o di rete.

## **Convertire un Mesh in un TriMesh**

`TriMesh.fromMesh` triangola il mesh sorgente in un buffer di vertici piatto. Con `useFloat` le posizioni sono memorizzate come float a 32 bit:

{{< highlight "java" >}}
Mesh srcMesh = new Box().toMesh();
TriMesh tri = TriMesh.fromMesh(srcMesh, true);
System.out.println(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **Leggere i vertici**

I vertici vengono letti campo per campo. Il campo viene cercato nella `VertexDeclaration` per la sua semantica:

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

`TriMesh` è immutabile una volta costruito — non può crescere come `Mesh`. Usalo quando la geometria è definitiva (tipicamente subito prima dell'export o del rendering), e conserva `Mesh` finché stai ancora modificando la topologia.

{{% /alert %}}

## **Ricostruire da buffer grezzi**

`writeVerticesTo` e `getIntIndices` esportano i buffer grezzi di un TriMesh; `TriMesh.fromRawData` ne ricostruisce uno da quei buffer e da una dichiarazione di vertici — la via rapida per fare streaming o caching della geometria senza toccare la classe `Mesh`:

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
