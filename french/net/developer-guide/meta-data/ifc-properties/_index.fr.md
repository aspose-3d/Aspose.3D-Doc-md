---
title: "Prise en charge des propriétés IFC"
type: docs
linkTitle: "Prise en charge des propriétés IFC"
description: "Cette page de documentation montre comment lire les propriétés d'un fichier IFC avec Aspose.3D for .NET."
weight: 15
url: /fr/net/ifc-properties/
---

## Aperçu

La prise en charge des propriétés IFC est une fonctionnalité d'Aspose.3D permettant aux développeurs de lire les jeux de propriétés et les quantités d'éléments définis dans les fichiers IFC. Ces propriétés sont stockées dans les entités `IFCPROPERTYSET` et `IFCELEMENTQUANTITY` et accessibles via la méthode `A3DObject.GetProperty`.

## Qu'est-ce que la prise en charge des propriétés IFC ?

Dans le schéma IFC, les éléments de bâtiment peuvent avoir des jeux de propriétés associés (`IFCPROPERTYSET`) et des quantités d'éléments (`IFCELEMENTQUANTITY`). Aspose.3D les mappe vers une interface de propriété générique, exposée via `A3DObject.GetProperty(string propertyName)`. Cela permet de lire des valeurs telles que la résistance au feu, la transmission thermique ou les quantités de matériaux directement depuis le modèle 3D.

## Pourquoi utiliser la prise en charge des propriétés IFC ?

* Accéder à des données sémantiques riches sans analyser le fichier IFC manuellement.
* Activer des processus aval comme l'estimation des coûts, la vérification de conformité ou l'export de données.
* Combiner informations géométriques et non géométriques dans un flux de travail unique.

## Lire les propriétés IFC

Chargez le fichier IFC, parcourez la hiérarchie des nœuds et lisez les propriétés d'un élément :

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

Pour le fichier d'exemple, la sortie est par exemple :

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Les éléments porteurs portent aussi des propriétés de dimensions — par exemple `ifc:Length` d'une poutre de cet échantillon se lit `82.5`.

### Lire une propriété par son nom

`GetProperty` renvoie directement la valeur de la propriété, ou `null` lorsqu'elle n'existe pas. Pour vérifier l'existence d'abord, utilisez la collection de propriétés :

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

### Notes

* Les noms de propriétés définis dans un fichier IFC portent le préfixe `ifc:` pour éviter les conflits avec les propriétés natives.
* Les noms de propriétés sont sensibles à la casse et doivent correspondre aux noms définis dans le fichier IFC.
* `GetProperty` renvoie un `object` ; convertissez vers le type approprié (par exemple `double`, `string`) si nécessaire.
* Cet exemple illustre la lecture des propriétés depuis un `Node` ; mais tout descendant de `A3DObject` peut utiliser `GetProperty`.
