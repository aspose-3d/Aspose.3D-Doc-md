---
title: "Unterstützung für IFC-Eigenschaften"
type: docs
linkTitle: "Unterstützung für IFC-Eigenschaften"
description: "Diese Dokumentationsseite zeigt, wie man mit Aspose.3D for Java Eigenschaften aus einer IFC-Datei liest."
weight: 15
url: /de/java/ifc-properties/
---

## Überblick

Die Unterstützung für IFC-Eigenschaften ist ein Feature von Aspose.3D, das Entwicklern das Lesen von Eigenschaftssätzen und Elementmengen ermöglicht, die in IFC-Dateien definiert sind. Diese Eigenschaften sind in den Entitäten `IFCPROPERTYSET` und `IFCELEMENTQUANTITY` gespeichert und über die Methode `A3DObject.getProperty` zugänglich.

## Was ist die Unterstützung für IFC-Eigenschaften?

Im IFC-Schema können Bauelemente zugeordnete Eigenschaftssätze (`IFCPROPERTYSET`) und Elementmengen (`IFCELEMENTQUANTITY`) besitzen. Aspose.3D bildet diese auf eine generische Eigenschaftsschnittstelle ab, verfügbar gemacht über `A3DObject.getProperty(String propertyName)`. So lassen sich Werte wie Feuerwiderstandsklasse, Wärmedurchlässigkeit oder Materialmengen direkt aus dem 3D-Modell abrufen.

## Warum die Unterstützung für IFC-Eigenschaften verwenden?

* Zugriff auf reichhaltige semantische Daten ohne manuelles Parsen der IFC-Datei.
* Ermöglicht nachgelagerte Prozesse wie Kostenkalkulation, Konformitätsprüfung oder Datenexport.
* Kombination geometrischer und nicht-geometrischer Informationen in einem einzigen Arbeitsablauf.

## IFC-Eigenschaften lesen

Laden Sie die IFC-Datei, durchlaufen Sie die Knotenhierarchie und lesen Sie die Eigenschaften eines Elements:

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

Für die Beispieldatei wird zum Beispiel ausgegeben:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Konstruktionsbauteile tragen auch Maß-Eigenschaften — zum Beispiel liest sich `ifc:Length` an einem Träger dieses Beispiels als `82.5`.

### Eine Eigenschaft nach Namen lesen

`getProperty` liefert den Wert der Eigenschaft direkt zurück, oder `null`, wenn die Eigenschaft nicht existiert. Um zuerst die Existenz zu prüfen, verwenden Sie die Eigenschaftssammlung:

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

### Hinweise

* In einer IFC-Datei definierte Eigenschaftsnamen tragen das Präfix `ifc:`, um Konflikte mit nativen Eigenschaften zu vermeiden.
* Eigenschaftsnamen unterscheiden Groß- und Kleinschreibung und müssen exakt den in der IFC-Datei definierten Namen entsprechen.
* `getProperty` gibt ein `Object` zurück; wandeln Sie bei Bedarf in den passenden Typ um (z. B. `Double`, `String`).
* Dieser Beispielcode zeigt das Abrufen von Eigenschaften von `Node`; jeder Nachfahre von `A3DObject` kann jedoch `getProperty` verwenden.
