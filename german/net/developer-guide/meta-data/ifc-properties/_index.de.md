---
title: "Unterstützung für IFC-Eigenschaften"
type: docs
linkTitle: "Unterstützung für IFC-Eigenschaften"
description: "Diese Seite zeigt, wie man mit Aspose.3D for .NET Eigenschaften aus einer IFC-Datei liest."
weight: 15
url: /de/net/ifc-properties/
---

## Überblick

Die Unterstützung von IFC-Eigenschaften ist eine Funktion von Aspose.3D, mit der Entwickler Eigenschaftensätze und Elementmengen lesen können, die in IFC-Dateien definiert sind. Diese Eigenschaften werden in den Entitäten `IFCPROPERTYSET` und `IFCELEMENTQUANTITY` gespeichert und über die Methode `A3DObject.GetProperty` zugänglich gemacht.

## Was ist die Unterstützung von IFC-Eigenschaften?

Im IFC-Schema können Bauelemente zugeordnete Eigenschaftensätze (`IFCPROPERTYSET`) und Elementmengen (`IFCELEMENTQUANTITY`) haben. Aspose.3D bildet diese auf eine generische Eigenschaftsschnittstelle ab, die über `A3DObject.GetProperty(string propertyName)` bereitgestellt wird. So lassen sich Werte wie Feuerwiderstandsklasse, Wärmedurchgang oder Materialmengen direkt aus dem 3D-Modell lesen.

## Warum IFC-Eigenschaften verwenden?

* Zugriff auf reichhaltige semantische Daten ohne manuelles Parsen der IFC-Datei.
* Ermöglicht nachgelagerte Prozesse wie Kostenschätzung, Konformitätsprüfung oder Datenexport.
* Kombination geometrischer und nicht-geometrischer Informationen in einem einzigen Workflow.

## IFC-Eigenschaften lesen

Laden Sie die IFC-Datei, durchlaufen Sie die Knotenhierarchie und lesen Sie die Eigenschaften eines Elements:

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

Für die Beispieldatei ist die Ausgabe zum Beispiel:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Tragende Elemente tragen auch Maßeigenschaften — beispielsweise liest sich `ifc:Length` eines Balkens dieses Samples als `82.5`.

### Eine Eigenschaft über den Namen lesen

`GetProperty` liefert direkt den Wert der Eigenschaft oder `null`, wenn sie nicht existiert. Um zuerst die Existenz zu prüfen, verwenden Sie die Eigenschaftssammlung:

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

### Hinweise

* Die in einer IFC-Datei definierten Eigenschaftsnamen tragen das Präfix `ifc:`, um Konflikte mit nativen Eigenschaften zu vermeiden.
* Eigenschaftsnamen unterscheiden Groß-/Kleinschreibung und müssen den in der IFC-Datei definierten Namen entsprechen.
* `GetProperty` gibt ein `object` zurück; wandeln Sie bei Bedarf in den passenden Typ (z. B. `double`, `string`) um.
* Dieses Beispiel zeigt das Lesen von Eigenschaften aus einem `Node`; jeder Nachkomme von `A3DObject` kann jedoch `GetProperty` verwenden.
