---
title: "Unterstützung für IFC-Gruppen"
type: docs
linkTitle: "Unterstützung für IFC-Gruppen"
description: "Diese Dokumentationsseite zeigt, wie man mit Aspose.3D for Java die semantische Hierarchie aus einer IFC-Datei liest."
weight: 14
url: /de/java/ifc-group/
---

# Unterstützung für IFC-Gruppen

## Überblick

IFC-Gruppen sind ein Feature von Aspose.3D, das Entwicklern das Arbeiten mit semantischen Gruppen ermöglicht, die in IFC-Dateien definiert sind. Im Gegensatz zur traditionellen geometrischen Hierarchie bieten IFC-Gruppen eine Möglichkeit, Bauelemente mit sinnvoller Gruppierung darzustellen und so reichere Datenextraktion und -verarbeitung zu ermöglichen.

## Was ist eine IFC-Gruppe?

Im IFC-Format (Industry Foundation Classes) werden Gruppen verwendet, um eine semantisch basierte Hierarchie zu schaffen, die verwandte Entitäten (z. B. Wände, Türen) unter einer gemeinsamen Kennung zusammenfasst. Aspose.3D stellt diese Gruppen über die Klasse `Group` bereit und erlaubt den Zugriff auf den Gruppennamen, die semantischen Informationen und die Kindknoten.

## Warum IFC-Gruppen verwenden?

Die Verwendung von IFC-Gruppen fügt dem ansonsten rein geometrischen Szenengraphen semantischen Kontext hinzu und erleichtert das Abfragen, Filtern und Verarbeiten von Bauelementen nach ihrer realen Bedeutung. Sie vereinfacht Aufgaben wie das Extrahieren bestimmter Baukomponenten, das Anwenden von Materialüberschreibungen oder das Erstellen detaillierter Berichte.

## Auf Gruppeninformationen zugreifen

Nach dem Laden der IFC-Datei werden Gruppen in der `Library` der Szene gespeichert — durchlaufen Sie sie und prüfen Sie Name, Untergruppen und zugeordnete Knoten jeder Gruppe:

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

## Beispielcode

Das folgende End-to-End-Beispiel lädt eine IFC-Datei und gibt die semantische Hierarchie aus — zuerst die Gruppen der obersten Ebene, dann ihre verschachtelten Untergruppen. Die rekursive Druckmethode ist eine Methode Ihrer Klasse:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group && ((Group) obj).getParent() == null) {
        printGroup((Group) obj, "");
    }
}
{{< /highlight >}}

mit der rekursiven Druckmethode, die daneben definiert ist:

{{< highlight "java" >}}
void printGroup(Group group, String indent) {
    System.out.println(indent + group.getName() + " (nodes: " + group.getNodes().size() + ")");
    for (Group child : group.getGroups()) {
        printGroup(child, indent + "  ");
    }
}
{{< /highlight >}}

Für ein aus Revit exportiertes Beispielprojekt gibt dies die Gruppenstruktur des Modells aus, zum Beispiel:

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
