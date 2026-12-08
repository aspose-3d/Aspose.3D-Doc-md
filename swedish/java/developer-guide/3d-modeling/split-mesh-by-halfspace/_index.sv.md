---
title: "Hur man delar ett mesh med HalfSpace i Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Lär dig dela 3D-meshar med HalfSpace-plan i Aspose.3D"
url: /sv/java/split-mesh-by-halfspace/
weight: 10
---

# Dela meshar med HalfSpace i Aspose.3D

Denna handledning visar hur man använder Aspose.3D för att utföra mesh-delningar med HalfSpace-plan. Denna teknik är användbar för att extrahera specifika delar av en 3D-modell baserat på rumsliga kriterier.

## Förstå HalfSpace-operationer

En HalfSpace (halvrymd) representerar ett oändligt rum delat av ett plan. Kombinerat med Aspose.3D:s booleska operationer låter det dig extrahera de delar av en mesh som ligger på ena sidan av det definierade planet.

### Nyckelkoncept:
- **HalfSpace**: representerar ett oändligt rum delat av ett plan, definierat av dess `normal` (normalvektor) och en `position` på planet
- **Booleska operationer**: används för att extrahera mesh-delar i förhållande till HalfSpace
- **Positiv sida**: den del av rummet som planetets normalvektor pekar mot

{{% alert color="primary" %}}

Booleska operationer är en licensierad funktion — utan en giltig licens kastar operationen en `TrialException`. Se [Licensiering](https://docs.aspose.com/3d/java/licensing/).

{{% /alert %}}

## Kodexempel: dela ett mesh med HalfSpace

Följande kod visar hur man skapar en enkel lådmesh och delar den med ett HalfSpace-plan:

{{< highlight "java" >}}
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).toMesh();
Node boxNode = scene.getRootNode().createChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace();
halfSpace.setNormal(new Vector3(0, 0, 1));
halfSpace.setPosition(new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane - the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.setOperator(BooleanOperation.SUB);
op.setFirst(BooleanOperand.of(boxNode));
op.setSecond(BooleanOperand.of(halfSpace));
Mesh splitResult = op.toMesh();

// Add the result to the scene and save
scene.getRootNode().createChildNode("SplitResult", splitResult);
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONTOBJ);

System.out.println("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

### Definiera skärplanet
- Planetets normalvektor `(0, 0, 1)` pekar mot +Z
- Positionen är en punkt på planet, så planetet är `z = 0.5`
- Planetets positiva sida är området där `z > 0.5`

### Utföra operationen
- Operationen `SUB` med en `HalfSpace`-operand returnerar den del av meshen som ligger på planetets positiva sida
- Endast det behållna fragmentet returneras som en ny mesh, den ursprungliga meshen ändras inte

### Spara resultatet
- Format som stöds inkluderar OBJ, STL, FBX, glTF med flera

## Avancerad användning

### Få den andra sidan av snittet

Vänd planetets normalvektor för att i stället behålla delen under `z = 0.5`:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0, 0, -1));
{{< /highlight >}}

### Justera skärplanet

En annan orientering — ett snitt i 45 graders vinkel i XZ-planet:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0.7071, 0, 0.7071));
halfSpace.setPosition(new Vector3(0, 0, 1));
{{< /highlight >}}

Denna implementation demonstrerar kärnfunktionaliteten i Aspose.3D:s mesh-delningsfunktioner med HalfSpace-plan, vilket möjliggör exakt extraktion av 3D-geometri baserat på rumsliga kriterier.
