---
title: "Stöd för IFC-grupper"
type: docs
linkTitle: "Stöd för IFC-grupper"
description: "Denna dokumentationssida visar hur man läser semantisk hierarki från en IFC-fil med Aspose.3D for Java."
weight: 14
url: /sv/java/ifc-group/
---

# Stöd för IFC-grupper

## Översikt

IFC-grupper är en funktion i Aspose.3D som låter utvecklare arbeta med de semantiska grupper som definieras i IFC-filer. Till skillnad från den traditionella geometriska hierarkin erbjuder IFC-grupper ett sätt att representera byggelement med meningsfull gruppering, vilket möjliggör rikare dataextraktion och hantering.

## Vad är en IFC-grupp?

I IFC-formatet (Industry Foundation Classes) används grupper för att skapa en semantikbaserad hierarki som grupperar relaterade entiteter (t.ex. väggar, dörrar) under en gemensam identifierare. Aspose.3D exponerar dessa grupper via klassen `Group`, vilket ger tillgång till gruppens namn, semantiska information och underordnade noder.

## Varför använda IFC-grupper?

Användning av IFC-grupper lägger till semantisk kontext i det annars rent geometriska scen-graphen, vilket gör det lättare att fråga, filtrera och bearbeta byggelement efter deras verkliga betydelse. Det förenklar uppgifter som att extrahera specifika byggnadskomponenter, tillämpa materialöverskridanden eller generera detaljerade rapporter.

## Komma åt gruppinformation

Grupper lagras i scenens `Library` efter att IFC-filen lästs in — iterera över den och granska varje grupps namn, undergrupper och associerade noder:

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

## Exempelkod

Följande helhetsexempel läser in en IFC-fil och skriver ut den semantiska hierarkin — först grupperna på toppnivå, sedan deras kapslade undergrupper. Den rekursiva skrivarmetoden är en metod i din klass:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group && ((Group) obj).getParent() == null) {
        printGroup((Group) obj, "");
    }
}
{{< /highlight >}}

med den rekursiva skrivarmetoden definierad bredvid:

{{< highlight "java" >}}
void printGroup(Group group, String indent) {
    System.out.println(indent + group.getName() + " (nodes: " + group.getNodes().size() + ")");
    for (Group child : group.getGroups()) {
        printGroup(child, indent + "  ");
    }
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
