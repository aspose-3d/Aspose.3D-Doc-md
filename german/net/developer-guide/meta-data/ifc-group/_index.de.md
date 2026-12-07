---
title: "Unterstützung für IFC-Gruppen"
type: docs
linkTitle: "Unterstützung für IFC-Gruppen"
description: "Diese Dokumentationsseite zeigt, wie man mit Aspose.3D for .NET die semantische Hierarchie aus einer IFC-Datei liest."
weight: 14
url: /de/net/ifc-group/
---

# Unterstützung für IFC-Gruppen

## Überblick

IFC-Gruppen sind eine kürzlich in Aspose.3D eingeführte Funktion, mit der Entwickler mit semantischen Gruppen arbeiten können, die in IFC-Dateien definiert sind. Anders als die traditionelle geometrische Hierarchie bietet die IFC-Gruppe eine Möglichkeit, Bauelemente mit sinnvoller Gruppierung darzustellen und so eine reichhaltigere Datenextraktion und -verarbeitung zu ermöglichen.

## Was ist eine IFC-Gruppe?

Im IFC-Format (Industry Foundation Classes) werden Gruppen genutzt, um eine semantische Hierarchie zu erzeugen, die verwandte Entitäten (z. B. Wände, Türen) unter einem gemeinsamen Identifikator zusammenfasst. Aspose.3D stellt diese Gruppen über die Klasse `Group` bereit und erlaubt Zugriff auf den Gruppennamen, die semantischen Informationen und die Kindknoten.

## Warum IFC-Gruppen verwenden?

IFC-Gruppen fügen dem ansonsten rein geometrischen Szenengraphen semantischen Kontext hinzu und erleichtern das Abfragen, Filtern und Verarbeiten von Bauelementen nach ihrer realen Bedeutung. Sie vereinfachen Aufgaben wie das Extrahieren bestimmter Baukomponenten, das Anwenden von Materialüberschreibungen oder das Erstellen detaillierter Berichte.

## Auf Gruppeninformationen zugreifen

Nach dem Laden einer IFC-Datei werden die Gruppen in der `Library` der Szene gespeichert — durchlaufen Sie sie und prüfen Sie Name, Untergruppen und zugeordnete Knoten jeder Gruppe:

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

## Codebeispiel

Das folgende End-to-End-Beispiel lädt eine IFC-Datei und gibt die semantische Hierarchie aus — zuerst die Gruppen der obersten Ebene, dann ihre verschachtelten Untergruppen:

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

Für ein aus Revit exportiertes Beispielprojekt gibt dies die Modellgruppenstruktur aus, z. B.:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

Das Laden von IFC-Dateien erfordert eine gültige Lizenz — unter der Testbeschränkung wirft der Loader eine `TrialException`.

{{% /alert %}}
