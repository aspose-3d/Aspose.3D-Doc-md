---
title: "Come dividere una mesh con HalfSpace in Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Scopri come dividere mesh 3D utilizzando piani HalfSpace in Aspose.3D"
url: /it/net/split-mesh-by-halfspace/
weight: 10
---

# Dividere mesh con HalfSpace in Aspose.3D

Questo tutorial mostra come usare Aspose.3D per eseguire operazioni di divisione delle mesh utilizzando piani HalfSpace. Questa tecnica è utile per estrarre parti specifiche di un modello 3D in base a criteri spaziali.

## Comprensione delle operazioni HalfSpace

Un HalfSpace (semispazio) rappresenta uno spazio infinito diviso da un piano. Combinato con le operazioni booleane di Aspose.3D, permette di estrarre le parti di una mesh che si trovano su un lato del piano definito.

### Concetti chiave:
- **HalfSpace**: rappresenta uno spazio infinito diviso da un piano, definito dalla sua `Normal` (normale) e da una `Position` sul piano
- **Operazioni booleane**: usate per estrarre le parti della mesh rispetto al HalfSpace
- **Lato positivo**: la parte dello spazio verso cui punta la normale del piano

{{% alert color="primary" %}}

Le operazioni booleane sono una funzionalità con licenza — senza una licenza valida l'operazione lancia una `TrialException`. Vedi [Licenze](https://docs.aspose.com/3d/net/licensing/).

{{% /alert %}}

## Esempio di codice: dividere una mesh con HalfSpace

Il seguente codice C# mostra come creare una semplice mesh a box e dividerla utilizzando un piano HalfSpace:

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

## Spiegazione del codice

### Requisiti dei namespace
{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;  // Contains HalfSpace and BooleanOperator classes
using Aspose.ThreeD.Utilities; // Contains Vector3 utilities
{{< /highlight >}}

### Definizione del piano di taglio
1. **Definizione del HalfSpace**:
   {{< highlight "csharp" >}}
   HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
   {{< /highlight >}}
   - Il primo parametro è la normale del piano, `(0, 0, 1)` punta verso +Z
   - Il secondo parametro è un punto sul piano, quindi il piano è `z = 0.5`
   - Il lato positivo del piano è la regione dove `z > 0.5`

### Esecuzione dell'operazione
{{< highlight "csharp" >}}
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();
{{< /highlight >}}
- L'operazione `Sub` con un operando `HalfSpace` restituisce la parte della mesh sul lato positivo del piano
- Viene restituito solo il frammento mantenuto come nuova mesh, la mesh originale non viene modificata

### Salvataggio del risultato
{{< highlight "csharp" >}}
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
- I formati supportati includono OBJ, STL, FBX, glTF e altri

## Utilizzo avanzato

### Ottenere l'altro lato del taglio
{{< highlight "csharp" >}}
// Flip the plane normal to keep the part below z = 0.5 instead
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, -1), new Vector3(0, 0, 0.5));
{{< /highlight >}}

### Regolazione del piano di taglio
{{< highlight "csharp" >}}
// Different orientation - angled cut at 45 degrees in the XZ plane
HalfSpace halfSpace = new HalfSpace(new Vector3(0.7071, 0, 0.7071), new Vector3(0, 0, 1));
{{< /highlight >}}

Questa implementazione dimostra la funzionalità principale delle capacità di divisione delle mesh di Aspose.3D utilizzando piani HalfSpace, consentendo l'estrazione precisa della geometria 3D in base a criteri spaziali.
