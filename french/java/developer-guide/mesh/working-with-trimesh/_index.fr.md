---
title: "Utilisation de TriMesh"
type: docs
weight: 30
url: /fr/java/working-with-trimesh/
description: "TriMesh est un maillage triangulaire économe en mémoire avec une disposition de sommets fixe — convertissez un Mesh en TriMesh, relisez les sommets ou déversez-les dans un flux."
---

# **Utilisation de TriMesh**

Un `Mesh` stocke des points de contrôle et des listes de polygones — flexible, mais avec une gestion gourmande en allocations. `TriMesh` est l'alternative pour la géométrie triangulaire pure : les sommets vivent dans un **tampon d'octets à disposition fixe** décrit par une `VertexDeclaration`, sans objets par sommet ni réallocation à l'agrandissement. C'est la structure adaptée aux grands maillages statiques et au streaming de géométrie vers du code de rendu ou réseau.

## **Convertir un Mesh en TriMesh**

`TriMesh.fromMesh` triangule le maillage source dans un tampon de sommets plat. Avec `useFloat`, les positions sont stockées en flottants 32 bits :

{{< highlight "java" >}}
Mesh srcMesh = new Box().toMesh();
TriMesh tri = TriMesh.fromMesh(srcMesh, true);
System.out.println(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **Relire les sommets**

Les sommets sont lus champ par champ. Le champ est recherché dans la `VertexDeclaration` par sa sémantique :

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

`TriMesh` est immuable une fois construit — il ne peut pas croître comme `Mesh`. Utilisez-le une fois votre géométrie finalisée (généralement juste avant l'export ou le rendu), et conservez `Mesh` tant que vous modifiez la topologie.

{{% /alert %}}

## **Reconstruire à partir de tampons bruts**

`writeVerticesTo` et `getIntIndices` exportent les tampons bruts d'un TriMesh ; `TriMesh.fromRawData` en reconstruit un à partir de ces tampons et d'une déclaration de sommets — le chemin rapide pour streamer ou mettre en cache de la géométrie sans toucher à la classe `Mesh` :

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
