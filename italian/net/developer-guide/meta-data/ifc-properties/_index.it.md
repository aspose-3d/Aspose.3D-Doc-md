---
title: "Supporto delle proprietà IFC"
type: docs
linkTitle: "Supporto delle proprietà IFC"
description: "Questa pagina mostra come leggere le proprietà da un file IFC usando Aspose.3D for .NET."
weight: 15
url: /it/net/ifc-properties/
---

## Panoramica

Il supporto delle proprietà IFC è una funzione di Aspose.3D che consente agli sviluppatori di leggere i set di proprietà e le quantità di elementi definiti nei file IFC. Queste proprietà sono memorizzate nelle entità `IFCPROPERTYSET` e `IFCELEMENTQUANTITY` e sono accessibili tramite il metodo `A3DObject.GetProperty`.

## Che cos'è il supporto delle proprietà IFC?

Nello schema IFC, gli elementi edili possono avere set di proprietà associati (`IFCPROPERTYSET`) e quantità di elementi (`IFCELEMENTQUANTITY`). Aspose.3D li mappa su un'interfaccia di proprietà generica, esposta tramite `A3DObject.GetProperty(string propertyName)`. Ciò consente di leggere valori come la resistenza al fuoco, la trasmittanza termica o le quantità di materiale direttamente dal modello 3D.

## Perché usare il supporto delle proprietà IFC?

* Accesso a dati semantici ricchi senza analizzare manualmente il file IFC.
* Abilita processi a valle come la stima dei costi, la verifica di conformità o l'export dei dati.
* Combinare informazioni geometriche e non geometriche in un unico flusso di lavoro.

## Leggere le proprietà IFC

Caricare il file IFC, percorrere la gerarchia dei nodi e leggere le proprietà di un elemento:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Utilities;

var scene = Scene.FromFile("sample.ifc");

// Collect the nodes and inspect their properties
var nodes = new System.Collections.Generic.Stack<Node>();
nodes.Push(scene.RootNode);
while (nodes.Count > 0)
{
    var node = nodes.Pop();
    foreach (Node child in node.ChildNodes)
        nodes.Push(child);

    foreach (var property in node.Properties)
    {
        if (property.Name.StartsWith("ifc:"))
            Console.WriteLine("{0}: {1} = {2}", node.Name, property.Name, property.Value);
    }
}
{{< /highlight >}}

Per il file di esempio l'output è, ad esempio:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Gli elementi portanti portano anche proprietà dimensionali — ad esempio `ifc:Length` di una trave di questo campione si legge `82.5`.

### Leggere una proprietà per nome

`GetProperty` restituisce direttamente il valore della proprietà, o `null` quando non esiste. Per verificare prima l'esistenza, usare la collezione delle proprietà:

{{< highlight "csharp" >}}
// Any node loaded from the IFC file - here the first node carrying ifc:Length
Node beam = /* pick a node from the walk above */;

// Get a property value by name, or null when absent
var length = beam.GetProperty("ifc:Length"); // 82.5 on this sample

// Or check existence first, then read the value
Property prop = beam.Properties.FindProperty("ifc:Length");
if (prop != null)
    Console.WriteLine($"Length: {prop.Value}"); // Length: 82.5
{{< /highlight >}}

### Note

* I nomi delle proprietà definiti in un file IFC portano il prefisso `ifc:` per evitare conflitti con le proprietà native.
* I nomi delle proprietà distinguono le maiuscole e devono corrispondere ai nomi definiti nel file IFC.
* `GetProperty` restituisce un `object`; convertire nel tipo appropriato (ad esempio `double`, `string`) quando necessario.
* Questo esempio mostra la lettura delle proprietà da un `Node`; ma qualsiasi discendente di `A3DObject` può usare `GetProperty`.
