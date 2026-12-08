---
title: "Stöd för IFC-egenskaper"
type: docs
linkTitle: "Stöd för IFC-egenskaper"
description: "Denna dokumentationssida visar hur man läser egenskaper från en IFC-fil med Aspose.3D for .NET."
weight: 15
url: /sv/net/ifc-properties/
---

## Översikt

Stöd för IFC-egenskaper är en funktion i Aspose.3D som låter utvecklare läsa egenskapsuppsättningar och elementmängder definierade i IFC-filer. Dessa egenskaper lagras i entiteterna `IFCPROPERTYSET` och `IFCELEMENTQUANTITY` och nås via metoden `A3DObject.GetProperty`.

## Vad är stöd för IFC-egenskaper?

I IFC-schemat kan byggelement ha associerade egenskapsuppsättningar (`IFCPROPERTYSET`) och elementmängder (`IFCELEMENTQUANTITY`). Aspose.3D mappar dem till ett generiskt egenskapsgränssnitt, exponerat via `A3DObject.GetProperty(string propertyName)`. Det möjliggör läsning av värden som brandklassning, värmegenomgång eller materialmängder direkt från 3D-modellen.

## Varför använda stöd för IFC-egenskaper?

* Tillgång till rik semantisk data utan att manuellt tolka IFC-filen.
* Möjliggör efterföljande processer som kostnadsuppskattning, efterlevnadskontroll eller dataexport.
* Kombinera geometrisk och icke-geometrisk information i ett enda arbetsflöde.

## Läsa IFC-egenskaper

Läs in IFC-filen, gå igenom nodhierarkin och läs ett elements egenskaper:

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

För exempelfilen är utdata till exempel:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Bärande element bär även dimensionsegenskaper — till exempel läses `ifc:Length` för en balk i detta sample som `82.5`.

### Läsa en egenskap via namn

`GetProperty` returnerar egenskapens värde direkt, eller `null` när den inte finns. För att först kontrollera existensen, använd egenskapssamlingen:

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

### Noteringar

* Egenskapsnamn definierade i en IFC-fil har prefixet `ifc:` för att undvika konflikter med inbyggda egenskaper.
* Egenskapsnamn skiljer på versaler/gemener och måste matcha namnen som definierats i IFC-filen.
* `GetProperty` returnerar ett `object`; casta till lämplig typ (t.ex. `double`, `string`) vid behov.
* Detta exempel visar läsning av egenskaper från en `Node`; men alla ättlingar till `A3DObject` kan använda `GetProperty`.
