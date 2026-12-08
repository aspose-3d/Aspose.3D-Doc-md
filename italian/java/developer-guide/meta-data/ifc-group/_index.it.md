---
title: "Supporto dei gruppi IFC"
type: docs
linkTitle: "Supporto dei gruppi IFC"
description: "Questa pagina di documentazione mostra come leggere la gerarchia semantica da un file IFC usando Aspose.3D for Java."
weight: 14
url: /it/java/ifc-group/
---

# Supporto dei gruppi IFC

## Panoramica

I gruppi IFC sono una funzionalità di Aspose.3D che consente agli sviluppatori di lavorare con i gruppi semantici definiti nei file IFC. A differenza della tradizionale gerarchia geometrica, i gruppi IFC offrono un modo per rappresentare elementi di costruzione con un raggruppamento significativo, permettendo un'estrazione e una manipolazione dei dati più ricche.

## Che cos'è un gruppo IFC?

Nel formato IFC (Industry Foundation Classes) i gruppi sono usati per creare una gerarchia basata sulla semantica che raccoglie entità correlate (per esempio muri, porte) sotto un identificatore comune. Aspose.3D espone questi gruppi tramite la classe `Group`, consentendo l'accesso al nome del gruppo, alle informazioni semantiche e ai nodi figli.

## Perché usare i gruppi IFC?

L'uso dei gruppi IFC aggiunge contesto semantico al grafo di scena altrimenti puramente geometrico, facilitando l'interrogazione, il filtraggio e l'elaborazione degli elementi di costruzione in base al loro significato reale. Semplifica attività come l'estrazione di componenti edilizi specifici, l'applicazione di sostituzioni di materiali o la generazione di report dettagliati.

## Accesso alle informazioni del gruppo

I gruppi sono memorizzati nella `Library` della scena dopo il caricamento del file IFC — scorri in ordine ed esamina il nome di ciascun gruppo, i suoi sottogruppi e i nodi associati:

{{< highlight "java" >}}
// Load an IFC file
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

// Iterate over groups
for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group) {
        Group group = (Group) obj;
        System.out.println("Group Name: " + group.getName());
        System.out.println(" Sub Groups: " + group.getGroups().size());
        System.out.println(" Associated Nodes: " + group.getNodes().size());
    }
}
{{< /highlight >}}

## Codice di esempio

Il seguente esempio end-to-end carica un file IFC e stampa la gerarchia semantica — prima i gruppi di primo livello, poi i loro sottogruppi annidati. Il metodo di stampa ricorsivo è un metodo della tua classe:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group && ((Group) obj).getParent() == null) {
        printGroup((Group) obj, "");
    }
}
{{< /highlight >}}

con il metodo di stampa ricorsivo definito accanto:

{{< highlight "java" >}}
void printGroup(Group group, String indent) {
    System.out.println(indent + group.getName() + " (nodes: " + group.getNodes().size() + ")");
    for (Group child : group.getGroups()) {
        printGroup(child, indent + "  ");
    }
}
{{< /highlight >}}

Per un progetto di esempio esportato da Revit stampa la struttura dei gruppi del modello, per esempio:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

Il caricamento dei file IFC richiede una licenza valida — con la restrizione di prova il loader lancia una `TrialException`.

{{% /alert %}}
