---
title: "Prise en charge des propriétés IFC"
type: docs
linkTitle: "Prise en charge des propriétés IFC"
description: "Cette page de documentation démontre comment lire des propriétés depuis un fichier IFC avec Aspose.3D for Java."
weight: 15
url: /fr/java/ifc-properties/
---

## Aperçu

La prise en charge des propriétés IFC est une fonctionnalité d'Aspose.3D qui permet aux développeurs de lire les jeux de propriétés et les quantités d'éléments définis dans les fichiers IFC. Ces propriétés sont stockées dans les entités `IFCPROPERTYSET` et `IFCELEMENTQUANTITY` et sont accessibles via la méthode `A3DObject.getProperty`.

## Qu'est-ce que la prise en charge des propriétés IFC ?

Dans le schéma IFC, les éléments de bâtiment peuvent posséder des jeux de propriétés associés (`IFCPROPERTYSET`) et des quantités d'éléments (`IFCELEMENTQUANTITY`). Aspose.3D les mappe vers une interface de propriétés générique, exposée via `A3DObject.getProperty(String propertyName)`. Cela permet de récupérer des valeurs comme la résistance au feu, la transmission thermique ou les quantités de matériaux directement depuis le modèle 3D.

## Pourquoi utiliser la prise en charge des propriétés IFC ?

* Accéder à des données sémantiques riches sans analyser le fichier IFC manuellement.
* Permettre des processus aval tels que l'estimation des coûts, la vérification de conformité ou l'export de données.
* Combiner informations géométriques et non géométriques dans un flux de travail unique.

## Lecture des propriétés IFC

Chargez le fichier IFC, parcourez la hiérarchie de nœuds et lisez les propriétés d'un élément :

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

Pour le fichier d'exemple, cela imprime par exemple :

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Les éléments structurels portent aussi des propriétés de dimensions — par exemple `ifc:Length` se lit `82.5` sur une poutre de cet exemple.

### Lire une propriété par son nom

`getProperty` renvoie directement la valeur de la propriété, ou `null` quand la propriété n'existe pas. Pour vérifier d'abord l'existence, utilisez la collection de propriétés :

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

### Remarques

* Les noms de propriétés définis dans un fichier IFC sont préfixés par `ifc:` pour éviter les conflits avec les propriétés natives.
* Les noms de propriétés sont sensibles à la casse et doivent correspondre exactement aux noms définis dans le fichier IFC.
* `getProperty` renvoie un `Object` ; convertissez vers le type approprié (`Double`, `String`, etc.) au besoin.
* Cet exemple montre la récupération de propriétés depuis `Node` ; toutefois, tout descendant de `A3DObject` peut utiliser `getProperty`.
