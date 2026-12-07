---
title: "Stöd för IFC-grupper"
type: docs
linkTitle: "Stöd för IFC-grupper"
description: "Denna dokumentationssida visar hur man läser semantisk hierarki från en IFC-fil med Aspose.3D for .NET."
weight: 14
url: /sv/net/ifc-group/
---

# Stöd för IFC-grupper

## Översikt

IFC-grupper är en nyligen introducerad funktion i Aspose.3D som låter utvecklare arbeta med semantiska grupper definierade i IFC-filer. Till skillnad från den traditionella geometriska hierarkin ger IFC-gruppen ett sätt att representera byggelement med meningsfull gruppering, vilket möjliggör rikare datauttag och hantering.

## Vad är en IFC-grupp?

I IFC-formatet (Industry Foundation Classes) används grupper för att skapa en semantisk hierarki som grupperar relaterade entiteter (t.ex. väggar, dörrar) under en gemensam identifierare. Aspose.3D exponerar dessa grupper via klassen `Group`, vilket ger tillgång till gruppens namn, semantisk information och barnnoder.

## Varför använda IFC-grupper?

IFC-grupper lägger till semantisk kontext till det annars rent geometriska scenadiagrammet, vilket gör det lättare att fråga, filtrera och bearbeta byggelement efter deras verkliga betydelse. De förenklar uppgifter som att extrahera specifika byggnadskomponenter, applicera materialöverskrivningar eller generera detaljerade rapporter.

## Komma åt gruppinformation

Efter att en IFC-fil har lästs in lagras grupperna i scenens `Library` — iterera över den och granska varje grupps namn, undergrupper och associerade noder:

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

## Kodexempel

Följande heltäckande exempel läser in en IFC-fil och skriver ut den semantiska hierarkin — först grupperna på översta nivån, sedan deras kapslade undergrupper:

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

För ett exempelprojekt exporterat från Revit skriver detta ut modellens gruppstruktur, till exempel:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

Inläsning av IFC-filer kräver en giltig licens — under provbegränsningen kastar läsaren en `TrialException`.

{{% /alert %}}
