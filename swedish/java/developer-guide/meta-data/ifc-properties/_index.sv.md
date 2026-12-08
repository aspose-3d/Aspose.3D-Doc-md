---
title: "Stöd för IFC-egenskaper"
type: docs
linkTitle: "Stöd för IFC-egenskaper"
description: "Denna dokumentationssida visar hur man läser egenskaper från en IFC-fil med Aspose.3D for Java."
weight: 15
url: /sv/java/ifc-properties/
---

## Översikt

Stöd för IFC-egenskaper är en funktion i Aspose.3D som låter utvecklare läsa egenskapsuppsättningar och elementkvantiteter som definieras i IFC-filer. Dessa egenskaper lagras i entiteterna `IFCPROPERTYSET` och `IFCELEMENTQUANTITY` och kan nås via metoden `A3DObject.getProperty`.

## Vad är stöd för IFC-egenskaper?

I IFC-schemat kan byggelement ha associerade egenskapsuppsättningar (`IFCPROPERTYSET`) och elementkvantiteter (`IFCELEMENTQUANTITY`). Aspose.3D mappar dessa till ett generiskt egenskapsgränssnitt, exponerat via `A3DObject.getProperty(String propertyName)`. Detta möjliggör hämtning av värden som brandklassning, värmegenomsläpplighet eller materialkvantiteter direkt från 3D-modellen.

## Varför använda stöd för IFC-egenskaper?

* Tillgång till rik semantisk data utan att analysera IFC-filen manuellt.
* Möjliggör efterföljande processer som kostnadsuppskattning, efterlevnadskontroll eller dataexport.
* Kombinerar geometrisk och icke-geometrisk information i ett enda arbetsflöde.

## Läsa IFC-egenskaper

Läs in IFC-filen, gå igenom nodhierarkin och läs ett elements egenskaper:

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

För exempelfilen skrivs till exempel ut:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Konstruktionsbärverk bär även måttegenskaper — till exempel läses `ifc:Length` som `82.5` på en av balkarna i detta exempel.

### Läsa en egenskap efter namn

`getProperty` returnerar egenskapens värde direkt, eller `null` när egenskapen inte finns. För att först kontrollera existensen, använd egenskapssamlingen:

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

### Anmärkningar

* Egenskapsnamn som definierats i en IFC-fil har prefixet `ifc:` för att undvika konflikter med inbyggda egenskaper.
* Egenskapsnamn skiljer på versaler och gemener och måste exakt matcha namnen som definierats i IFC-filen.
* `getProperty` returnerar ett `Object`; casta till lämplig typ (t.ex. `Double`, `String`) vid behov.
* Den här exempelkoden demonstrerar hämtning av egenskaper från `Node`; dock kan alla ättlingar till `A3DObject` använda `getProperty`.
