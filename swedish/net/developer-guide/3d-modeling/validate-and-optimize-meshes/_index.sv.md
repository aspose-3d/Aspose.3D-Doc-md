---
title: Validera och optimera mesh
type: docs
weight: 30
url: /sv/net/validate-and-optimize-meshes/
description: "Aspose.3D for .NET kan kontrollera om ett mesh är ett manifold-mesh och optimera meshets minnesanvändning genom att eliminera duplicerade kontrollpunkter."
---

# **Kontrollera om ett mesh är ett manifold-mesh**
Ett mesh är ett manifold-mesh när varje kant delas av exakt två polygoner — meshet bildar en sluten, vattentät yta. Flera operationer, som booleska operationer, kräver manifold-mesh som operander. Metoden `Mesh.IsManifold()` kontrollerar detta; resultatet cachas inte, varje anrop räknar om det:

{{< highlight "csharp" >}}
// Check if a mesh is manifold
var box = new Box(1, 1, 1).ToMesh();
Console.WriteLine("The box mesh is manifold: {0}", box.IsManifold());
{{< /highlight >}}

# **Optimera meshets minnesanvändning**
Verkliga modeller exporterade från CAD- eller DCC-verktyg innehåller ofta duplicerade kontrollpunkter — identiska vertexpositioner lagrade flera gånger. Metoden `Mesh.Optimize()` eliminerar duplicerade kontrollpunkter för att minska meshets minnesanvändning:

{{< highlight "csharp" >}}
var box = new Box(1, 1, 1).ToMesh();
// Eliminate duplicated control points to reduce memory usage
var optimized = box.Optimize(true);
Console.WriteLine("The optimized mesh is manifold: {0}", optimized.IsManifold());

// Fine-tune the tolerances used when comparing control points
var fineTuned = box.Optimize(true, 1e-8f, 1e-9f, 1e-8f);
Console.WriteLine("Control points: {0}", fineTuned.ControlPoints.Count);
{{< /highlight >}}

Överladdningen med fyra parametrar låter dig ange toleranserna som används vid jämförelse av kontrollpunkter, normaler och UV-koordinater — vertexer närmare än toleransen betraktas som identiska och slås samman.
