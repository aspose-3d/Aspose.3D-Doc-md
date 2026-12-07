---
title: "Supporto dei gruppi IFC"
type: docs
linkTitle: "Supporto dei gruppi IFC"
description: "Questa pagina di documentazione mostra come leggere la gerarchia semantica da un file IFC usando Aspose.3D for .NET."
weight: 14
url: /it/net/ifc-group/
---

# Supporto dei gruppi IFC

## Panoramica

I gruppi IFC sono una funzione introdotta di recente in Aspose.3D che consente agli sviluppatori di lavorare con i gruppi semantici definiti nei file IFC. A differenza della gerarchia geometrica tradizionale, il gruppo IFC offre un modo per rappresentare gli elementi edili con un raggruppamento significativo, consentendo un'estrazione e una manipolazione dei dati più ricche.

## Cos'è un gruppo IFC?

Nel formato IFC (Industry Foundation Classes), i gruppi vengono usati per creare una gerarchia semantica che raggruppa entità correlate (es. muri, porte) sotto un identificatore comune. Aspose.3D espone questi gruppi attraverso la classe `Group`, consentendo l'accesso al nome del gruppo, alle informazioni semantiche e ai nodi figli.

## Perché usare i gruppi IFC?

I gruppi IFC aggiungono contesto semantico al grafo di scena altrimenti puramente geometrico, semplificando l'interrogazione, il filtraggio e l'elaborazione degli elementi edili in base al loro significato reale. Semplificano attività come l'estrazione di componenti edilizi specifici, l'applicazione di override dei materiali o la generazione di report dettagliati.

## Accedere alle informazioni del gruppo

Dopo il caricamento di un file IFC, i gruppi sono memorizzati nella `Library` della scena — iterala ed esamina il nome di ogni gruppo, i sottogruppi e i nodi associati:

{{< highlight "csharp" >}}
// Load an IFC file
var scene = Scene.FromFile("IFC4_sample_project_rvt_2022.ifc");

// Iterate over groups
foreach (Group group in scene.Library.Where(obj => obj is Group))
{
    Console.WriteLine($"Group Name: {group.Name}");
    Console.WriteLine($" Sub Groups: {group.Groups.Count}");
    Console.WriteLine($" Associated Nodes: {group.Nodes.Count}");
}
{{< /highlight >}}

## Codice di esempio

Il seguente esempio end-to-end carica un file IFC e stampa la gerarchia semantica — prima i gruppi di primo livello, poi i loro sottogruppi annidati:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using System.Linq;

var scene = Scene.FromFile("IFC4_sample_project_rvt_2022.ifc");

void PrintGroup(Group group, string indent = "")
{
    Console.WriteLine($"{indent}{group.Name} (nodes: {group.Nodes.Count})");
    foreach (var child in group.Groups)
    {
        PrintGroup(child, indent + "  ");
    }
}

foreach (Group group in scene.Library.Where(obj => obj is Group).Cast<Group>().Where(g => g.Parent == null))
{
    PrintGroup(group);
}
{{< /highlight >}}

Per un progetto esempio esportato da Revit stampa la struttura dei gruppi del modello, ad esempio:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

Il caricamento dei file IFC richiede una licenza valida — sotto la restrizione di prova il loader lancia una `TrialException`.

{{% /alert %}}
