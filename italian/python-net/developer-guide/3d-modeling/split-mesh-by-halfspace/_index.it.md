---
title: "Come dividere una mesh con HalfSpace in Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Scopri come dividere mesh 3D utilizzando piani HalfSpace in Aspose.3D"
url: /it/python-net/split-mesh-by-halfspace/
weight: 10
---

# Dividere mesh con HalfSpace in Aspose.3D

Questo tutorial mostra come usare Aspose.3D per eseguire operazioni di divisione delle mesh utilizzando piani HalfSpace. Questa tecnica è utile per estrarre parti specifiche di un modello 3D in base a criteri spaziali.

## Comprensione delle operazioni HalfSpace

Un HalfSpace (semispazio) rappresenta uno spazio infinito diviso da un piano. Combinato con le operazioni booleane di Aspose.3D, permette di estrarre le parti di una mesh che si trovano su un lato del piano definito.

### Concetti chiave:
- **HalfSpace**: rappresenta uno spazio infinito diviso da un piano, definito dalla sua `normal` (normale) e da una `position` sul piano
- **Operazioni booleane**: usate per estrarre le parti della mesh rispetto al HalfSpace
- **Lato positivo**: la parte dello spazio verso cui punta la normale del piano

{{% alert color="primary" %}}

Le operazioni booleane sono una funzionalità con licenza — senza una licenza valida l'operazione lancia una `TrialException`. Vedi [Licenze](https://docs.aspose.com/3d/python-net/licensing/).

{{% /alert %}}

## Esempio di codice: dividere una mesh con HalfSpace

Il seguente codice mostra come creare una semplice mesh a box e dividerla utilizzando un piano HalfSpace:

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

### Definizione del piano di taglio
- La normale del piano, `(0, 0, 1)`, punta verso +Z
- La posizione è un punto sul piano, quindi il piano è `z = 0.5`
- Il lato positivo del piano è la regione dove `z > 0.5`

### Esecuzione dell'operazione
- L'operazione `SUB` con un operando `HalfSpace` restituisce la parte della mesh sul lato positivo del piano
- Viene restituito solo il frammento mantenuto come nuova mesh, la mesh originale non viene modificata

### Salvataggio del risultato
- I formati supportati includono OBJ, STL, FBX, glTF e altri

## Utilizzo avanzato

### Ottenere l'altro lato del taglio

Capovolgi la normale del piano per conservare la parte sotto `z = 0.5` invece:

{{< highlight "python" >}}
half_space.normal = Vector3(0.0, 0.0, -1.0)
{{< /highlight >}}

### Regolazione del piano di taglio

Un orientamento diverso — un taglio inclinato di 45 gradi nel piano XZ:

{{< highlight "python" >}}
half_space.normal = Vector3(0.7071, 0.0, 0.7071)
half_space.position = Vector3(0.0, 0.0, 1.0)
{{< /highlight >}}

Questa implementazione dimostra la funzionalità principale delle capacità di divisione delle mesh di Aspose.3D utilizzando piani HalfSpace, consentendo l'estrazione precisa della geometria 3D in base a criteri spaziali.
