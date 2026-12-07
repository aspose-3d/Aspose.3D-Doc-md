---
title: "Prise en charge des groupes IFC"
type: docs
linkTitle: "Prise en charge des groupes IFC"
description: "Cette page de documentation montre comment lire la hiérarchie sémantique d'un fichier IFC avec Aspose.3D for .NET."
weight: 14
url: /fr/net/ifc-group/
---

# Prise en charge des groupes IFC

## Aperçu

Les groupes IFC sont une fonctionnalité récemment introduite dans Aspose.3D qui permet aux développeurs de travailler avec des groupes sémantiques définis dans les fichiers IFC. Contrairement à la hiérarchie géométrique traditionnelle, le groupe IFC offre un moyen de représenter les éléments de bâtiment avec un regroupement significatif, permettant une extraction et une manipulation de données plus riches.

## Qu'est-ce qu'un groupe IFC ?

Dans le format IFC (Industry Foundation Classes), les groupes servent à créer une hiérarchie sémantique regroupant les entités liées (murs, portes…) sous un identifiant commun. Aspose.3D expose ces groupes via la classe `Group`, permettant d'accéder au nom du groupe, à ses informations sémantiques et à ses nœuds enfants.

## Pourquoi utiliser les groupes IFC ?

Les groupes IFC ajoutent un contexte sémantique au graphe de scène autrement purement géométrique, facilitant l'interrogation, le filtrage et le traitement des éléments de bâtiment selon leur signification réelle. Ils simplifient des tâches comme l'extraction de composants de construction spécifiques, l'application de remplacements de matériaux ou la génération de rapports détaillés.

## Accéder aux informations de groupe

Après le chargement d'un fichier IFC, les groupes sont stockés dans la `Library` de la scène — parcourez-la et examinez le nom de chaque groupe, ses sous-groupes et ses nœuds associés :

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

## Exemple de code

L'exemple de bout en bout suivant charge un fichier IFC et imprime la hiérarchie sémantique — d'abord les groupes de premier niveau, puis leurs sous-groupes imbriqués :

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

Pour un projet exemple exporté depuis Revit, cela imprime la structure des groupes du modèle, par exemple :

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

Le chargement de fichiers IFC nécessite une licence valide — sous la restriction d'essai, le chargeur lance une `TrialException`.

{{% /alert %}}
