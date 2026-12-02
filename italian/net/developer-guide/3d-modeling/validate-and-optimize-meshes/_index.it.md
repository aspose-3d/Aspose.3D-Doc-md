---
title: Validare e ottimizzare le mesh
type: docs
weight: 30
url: /it/net/validate-and-optimize-meshes/
description: "Aspose.3D for .NET può verificare se una mesh è manifold e ottimizzare l'uso di memoria della mesh eliminando i punti di controllo duplicati."
---

# **Verificare se una mesh è manifold**
Una mesh è manifold quando ogni spigolo è condiviso esattamente da due poligoni: la mesh forma una superficie chiusa e stagna. diverse operazioni, come quelle booleane, richiedono mesh manifold come operandi. Il metodo `Mesh.IsManifold()` lo verifica; il risultato non viene memorizzato nella cache, ogni chiamata lo ricalcola:

{{< highlight "csharp" >}}
// Check if a mesh is manifold
var box = new Box(1, 1, 1).ToMesh();
Console.WriteLine("The box mesh is manifold: {0}", box.IsManifold());
{{< /highlight >}}

# **Ottimizzare l'uso di memoria della mesh**
I modelli reali esportati da strumenti CAD o DCC spesso contengono punti di controllo duplicati: posizioni dei vertici identiche memorizzate più volte. Il metodo `Mesh.Optimize()` elimina i punti di controllo duplicati per ridurre l'uso di memoria della mesh:

{{< highlight "csharp" >}}
var box = new Box(1, 1, 1).ToMesh();
// Eliminate duplicated control points to reduce memory usage
var optimized = box.Optimize(true);
Console.WriteLine("The optimized mesh is manifold: {0}", optimized.IsManifold());

// Fine-tune the tolerances used when comparing control points
var fineTuned = box.Optimize(true, 1e-8f, 1e-9f, 1e-8f);
Console.WriteLine("Control points: {0}", fineTuned.ControlPoints.Count);
{{< /highlight >}}

L'overload con quattro parametri consente di specificare le tolleranze usate nel confronto di punti di controllo, normali e coordinate UV: i vertici più vicini della tolleranza sono considerati identici e fusi.
