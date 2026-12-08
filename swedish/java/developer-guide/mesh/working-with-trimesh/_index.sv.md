---
title: "Arbeta med TriMesh"
type: docs
weight: 30
url: /sv/java/working-with-trimesh/
description: "TriMesh är en minneseffektiv triangelmesh med fast vertexlayout – konvertera en Mesh till en TriMesh, läs tillbaka vertices eller töm dem i en ström."
---

# **Arbeta med TriMesh**

En `Mesh` lagrar kontrollpunkter och polygonlistor — flexibelt, men med allokeringstung bokföring. `TriMesh` är alternativet för ren triangeld geometri: vertices lever i en **bytebuffert med fast layout** som beskrivs av en `VertexDeclaration`, utan per-vertex-objekt och utan omallokering vid tillväxt. Det är rätt struktur för stora statiska meshar och för att strömma geometri till renderings- eller nätverkskod.

## **Konvertera en Mesh till en TriMesh**

`TriMesh.fromMesh` triangulerar källmeshen till en platt vertexbuffert. Med `useFloat` lagras positionerna som 32-bitars flyttal:

{{< highlight "java" >}}
Mesh srcMesh = new Box().toMesh();
TriMesh tri = TriMesh.fromMesh(srcMesh, true);
System.out.println(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **Läsa tillbaka vertices**

Vertices läses fält för fält. Fältet slås upp i `VertexDeclaration` via dess semantik:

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

`TriMesh` är oföränderlig när den väl är byggd — den kan inte växa som `Mesh`. Använd den när din geometri är klar (vanligtvis precis före export eller rendering), och behåll `Mesh` medan du fortfarande redigerar topologin.

{{% /alert %}}

## **Bygga om från råa buffertar**

`writeVerticesTo` och `getIntIndices` exporterar en TriMesh:s råa buffertar; `TriMesh.fromRawData` byggs om från dessa buffertar och en vertexdeklaration — den snabba vägen för att strömma eller cacha geometri utan att röra klassen `Mesh`:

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
