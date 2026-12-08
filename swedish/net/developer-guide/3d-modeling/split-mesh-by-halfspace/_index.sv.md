---
title: "Hur man delar ett mesh med HalfSpace i Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Lär dig dela 3D-meshar med HalfSpace-plan i Aspose.3D"
url: /sv/net/split-mesh-by-halfspace/
weight: 10
---

# Dela meshar med HalfSpace i Aspose.3D

Denna handledning visar hur man använder Aspose.3D för att utföra mesh-delningar med HalfSpace-plan. Denna teknik är användbar för att extrahera specifika delar av en 3D-modell baserat på rumsliga kriterier.

## Förstå HalfSpace-operationer

En HalfSpace (halvrymd) representerar ett oändligt rum delat av ett plan. Kombinerat med Aspose.3D:s booleska operationer låter det dig extrahera de delar av en mesh som ligger på ena sidan av det definierade planet.

### Nyckelkoncept:
- **HalfSpace**: representerar ett oändligt rum delat av ett plan, definierat av dess `Normal` (normalvektor) och en `Position` på planet
- **Booleska operationer**: används för att extrahera mesh-delar i förhållande till HalfSpace
- **Positiv sida**: den del av rummet som planetets normalvektor pekar mot

{{% alert color="primary" %}}

Booleska operationer är en licensierad funktion — utan en giltig licens kastar operationen en `TrialException`. Se [Licensiering](https://docs.aspose.com/3d/net/licensing/).

{{% /alert %}}

## Kodexempel: dela ett mesh med HalfSpace

Följande C#-kod visar hur man skapar en enkel lådmesh och delar den med ett HalfSpace-plan:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;
using Aspose.ThreeD.Utilities;

// Create a new 3D scene
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).ToMesh();
Node boxNode = scene.RootNode.CreateChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane — the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();

// Add the result to the scene and save
scene.RootNode.CreateChildNode("SplitResult", splitResult);
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);

Console.WriteLine("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

## Kodförklaring

### Namnrymdskrav
{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;  // Contains HalfSpace and BooleanOperator classes
using Aspose.ThreeD.Utilities; // Contains Vector3 utilities
{{< /highlight >}}

### Definiera skärplanet
1. **HalfSpace-definition**:
   {{< highlight "csharp" >}}
   HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
   {{< /highlight >}}
   - Den första parametern är planetets normalvektor, `(0, 0, 1)` pekar mot +Z
   - Den andra parametern är en punkt på planet, så planetet är `z = 0.5`
   - Planetets positiva sida är området där `z > 0.5`

### Utföra operationen
{{< highlight "csharp" >}}
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();
{{< /highlight >}}
- Operationen `Sub` med en `HalfSpace`-operand returnerar den del av meshen som ligger på planetets positiva sida
- Endast det behållna fragmentet returneras som en ny mesh, den ursprungliga meshen ändras inte

### Spara resultatet
{{< highlight "csharp" >}}
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
- Format som stöds inkluderar OBJ, STL, FBX, glTF med flera

## Avancerad användning

### Få den andra sidan av snittet
{{< highlight "csharp" >}}
// Flip the plane normal to keep the part below z = 0.5 instead
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, -1), new Vector3(0, 0, 0.5));
{{< /highlight >}}

### Justera skärplanet
{{< highlight "csharp" >}}
// Different orientation - angled cut at 45 degrees in the XZ plane
HalfSpace halfSpace = new HalfSpace(new Vector3(0.7071, 0, 0.7071), new Vector3(0, 0, 1));
{{< /highlight >}}

Denna implementation demonstrerar kärnfunktionaliteten i Aspose.3D:s mesh-delningsfunktioner med HalfSpace-plan, vilket möjliggör exakt extraktion av 3D-geometri baserat på rumsliga kriterier.
