---
title: "Hur man delar ett mesh med HalfSpace i Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Lär dig dela 3D-meshar med HalfSpace-plan i Aspose.3D"
url: /sv/python-net/split-mesh-by-halfspace/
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

Booleska operationer är en licensierad funktion — utan en giltig licens kastar operationen en `TrialException`. Se [Licensiering](https://docs.aspose.com/3d/python-net/licensing/).

{{% /alert %}}

## Kodexempel: dela ett mesh med HalfSpace

Följande kod visar hur man skapar en enkel lådmesh och delar den med ett HalfSpace-plan:

{{< highlight "python" >}}
from aspose.threed import License, Scene, FileFormat
from aspose.threed.entities import Box, HalfSpace, BooleanOperation, BooleanOperator, BooleanOperand
from aspose.threed.utilities import Vector3

scene = Scene()

# Create a box mesh
box_mesh = Box(2.0, 2.0, 2.0).to_mesh()
box_node = scene.root_node.create_child_node("Box", box_mesh)

# Create a half space whose plane passes through (0, 0, 0.5)
# and whose normal points to +Z
half_space = HalfSpace(Vector3(0.0, 0.0, 1.0), Vector3(0.0, 0.0, 0.5))

# Cut the box with the half space, this keeps the part of the box
# on the positive side of the plane - the part above z = 0.5
op = BooleanOperator()
op.operator = BooleanOperation.SUB
op.first = BooleanOperand.of(box_node)
op.second = BooleanOperand.of(half_space)
split_result = op.to_mesh()

# Add the result to the scene and save
scene.root_node.create_child_node("SplitResult", split_result)
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONT_OBJ)

print("Mesh split using HalfSpace completed successfully.")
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

{{< highlight "python" >}}
half_space.normal = Vector3(0.0, 0.0, -1.0)
{{< /highlight >}}

### Justera skärplanet

En annan orientering — ett snitt i 45 graders vinkel i XZ-planet:

{{< highlight "python" >}}
half_space.normal = Vector3(0.7071, 0.0, 0.7071)
half_space.position = Vector3(0.0, 0.0, 1.0)
{{< /highlight >}}

Denna implementation demonstrerar kärnfunktionaliteten i Aspose.3D:s mesh-delningsfunktioner med HalfSpace-plan, vilket möjliggör exakt extraktion av 3D-geometri baserat på rumsliga kriterier.
