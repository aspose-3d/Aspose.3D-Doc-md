---
title: "Supporto delle proprietà IFC"
type: docs
linkTitle: "Supporto delle proprietà IFC"
description: "Questa pagina di documentazione mostra come leggere le proprietà da un file IFC usando Aspose.3D for Java."
weight: 15
url: /it/java/ifc-properties/
---

## Panoramica

Il supporto delle proprietà IFC è una funzionalità di Aspose.3D che consente agli sviluppatori di leggere i set di proprietà e le quantità degli elementi definiti nei file IFC. Queste proprietà sono memorizzate nelle entità `IFCPROPERTYSET` e `IFCELEMENTQUANTITY` e sono accessibili tramite il metodo `A3DObject.getProperty`.

## Che cos'è il supporto delle proprietà IFC?

Nello schema IFC gli elementi di costruzione possono possedere set di proprietà associati (`IFCPROPERTYSET`) e quantità di elementi (`IFCELEMENTQUANTITY`). Aspose.3D li mappa a un'interfaccia di proprietà generica, esposta tramite `A3DObject.getProperty(String propertyName)`. Questo permette di recuperare valori come la classe di resistenza al fuoco, la trasmittanza termica o le quantità di materiale direttamente dal modello 3D.

## Perché usare il supporto delle proprietà IFC?

* Accedere a dati semantici ricchi senza analizzare il file IFC manualmente.
* Abilitare processi a valle come la stima dei costi, la verifica di conformità o l'export dei dati.
* Combinare informazioni geometriche e non geometriche in un unico flusso di lavoro.

## Lettura delle proprietà IFC

Caricare il file IFC, attraversare la gerarchia dei nodi e leggere le proprietà di un elemento:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("sample.ifc");

// Collect the nodes and inspect their properties
java.util.Deque<Node> stack = new java.util.ArrayDeque<>();
stack.push(scene.getRootNode());
while (!stack.isEmpty()) {
    Node node = stack.pop();
    for (Node child : node.getChildNodes())
        stack.push(child);

    for (Property property : node.getProperties()) {
        if (property.getName().startsWith("ifc:"))
            System.out.println(node.getName() + ": " + property.getName() + " = " + property.getValue());
    }
}
{{< /highlight >}}

Per il file di esempio vengono stampati, per esempio:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Gli elementi strutturali trasportano anche proprietà dimensionali — per esempio `ifc:Length` si legge come `82.5` su una trave di questo esempio.

### Leggere una proprietà per nome

`getProperty` restituisce direttamente il valore della proprietà, oppure `null` quando la proprietà non esiste. Per verificare prima l'esistenza, usare la collezione delle proprietà:

{{< highlight "java" >}}
// Any node loaded from the IFC file - here the first node carrying ifc:Length
Node beam = /* pick a node from the walk above */;

// Get a property value by name, or null when absent
Object length = beam.getProperty("ifc:Length"); // 82.5 on this sample

// Or check existence first, then read the value
Property prop = beam.getProperties().findProperty("ifc:Length");
if (prop != null)
    System.out.println("Length: " + prop.getValue()); // Length: 82.5
{{< /highlight >}}

### Note

* I nomi delle proprietà definiti in un file IFC sono prefissati con `ifc:` per evitare conflitti con le proprietà native.
* I nomi delle proprietà distinguono maiuscole e minuscole e devono corrispondere esattamente ai nomi definiti nel file IFC.
* `getProperty` restituisce un `Object`; eseguire il cast al tipo appropriato (ad esempio `Double`, `String`) se necessario.
* Questo codice di esempio mostra il recupero delle proprietà da `Node`; tuttavia, qualsiasi discendente di `A3DObject` può usare `getProperty`.
