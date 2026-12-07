---
title: "Soporte de grupos IFC"
type: docs
linkTitle: "Soporte de grupos IFC"
description: "Esta página de documentación demuestra cómo leer la jerarquía semántica de un archivo IFC usando Aspose.3D for .NET."
weight: 14
url: /es/net/ifc-group/
---

# Soporte de grupos IFC

## Visión general

Los grupos IFC son una función recientemente introducida en Aspose.3D que permite a los desarrolladores trabajar con grupos semánticos definidos en archivos IFC. A diferencia de la jerarquía geométrica tradicional, el grupo IFC proporciona una forma de representar elementos de construcción con una agrupación significativa, permitiendo una extracción y manipulación de datos más rica.

## ¿Qué es un grupo IFC?

En el formato IFC (Industry Foundation Classes), los grupos se usan para crear una jerarquía semántica que agrupa entidades relacionadas (por ejemplo, muros, puertas) bajo un identificador común. Aspose.3D expone estos grupos a través de la clase `Group`, permitiendo acceder al nombre del grupo, su información semántica y sus nodos hijos.

## ¿Por qué usar grupos IFC?

Los grupos IFC añaden contexto semántico al grafo de escena de otro modo puramente geométrico, facilitando consultar, filtrar y procesar elementos de construcción según su significado real. Simplifican tareas como extraer componentes de construcción específicos, aplicar sustituciones de materiales o generar informes detallados.

## Acceder a la información de grupos

Tras cargar un archivo IFC, los grupos se almacenan en la `Library` de la escena — recórrala y examine el nombre de cada grupo, sus subgrupos y sus nodos asociados:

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

## Código de ejemplo

El siguiente ejemplo de extremo a extremo carga un archivo IFC e imprime la jerarquía semántica — primero los grupos de nivel superior, luego sus subgrupos anidados:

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

Para un proyecto de ejemplo exportado desde Revit esto imprime la estructura de grupos del modelo, por ejemplo:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

Cargar archivos IFC requiere una licencia válida — bajo la restricción de prueba el cargador lanza una `TrialException`.

{{% /alert %}}
