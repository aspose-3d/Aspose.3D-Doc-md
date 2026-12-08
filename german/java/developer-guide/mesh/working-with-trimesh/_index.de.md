---
title: "Arbeiten mit TriMesh"
type: docs
weight: 30
url: /de/java/working-with-trimesh/
description: "TriMesh ist ein speichereffizientes Dreiecks-Mesh mit festem Vertex-Layout – konvertieren Sie ein Mesh in ein TriMesh, lesen Sie Vertices zurück oder geben Sie sie in einen Stream aus."
---

# **Arbeiten mit TriMesh**

Ein `Mesh` speichert Kontrollpunkte und Polygonlisten — flexibel, aber mit allokationsintensiver Buchhaltung. `TriMesh` ist die Alternative für rein Dreiecks-Geometrie: Die Vertices liegen in einem **Byte-Buffer mit festem Layout**, beschrieben durch eine `VertexDeclaration`, ohne Vertex-Objekte und ohne Re-Allokation beim Wachstum. Sie ist die richtige Struktur für große statische Meshes und zum Streamen von Geometrie in Rendering- oder Netzwerk-Code.

## **Ein Mesh in ein TriMesh konvertieren**

`TriMesh.fromMesh` trianguliert das Quell-Mesh in einen flachen Vertex-Buffer. Mit `useFloat` werden die Positionen als 32-Bit-Floats gespeichert:

{{< highlight "java" >}}
Mesh srcMesh = new Box().toMesh();
TriMesh tri = TriMesh.fromMesh(srcMesh, true);
System.out.println(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **Vertices zurücklesen**

Vertices werden Feld für Feld gelesen. Das Feld wird über seine Semantik in der `VertexDeclaration` nachgeschlagen:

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

`TriMesh` ist nach dem Aufbau unveränderlich — es kann nicht wie `Mesh` wachsen. Verwenden Sie es, wenn Ihre Geometrie fertig ist (typischerweise direkt vor Export oder Rendering), und behalten Sie `Mesh`, solange Sie noch die Topologie bearbeiten.

{{% /alert %}}

## **Aus Roh-Buffern neu aufbauen**

`writeVerticesTo` und `getIntIndices` exportieren die Roh-Buffer eines TriMesh; `TriMesh.fromRawData` baut es aus diesen Buffern und einer Vertex-Deklaration wieder auf — der schnelle Weg, Geometrie zu streamen oder zu cachen, ohne die `Mesh`-Klasse zu berühren:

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
