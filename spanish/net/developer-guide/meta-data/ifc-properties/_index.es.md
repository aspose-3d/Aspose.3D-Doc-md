---
title: "Soporte de propiedades IFC"
type: docs
linkTitle: "Soporte de propiedades IFC"
description: "Esta página de documentación demuestra cómo leer propiedades de un archivo IFC usando Aspose.3D for .NET."
weight: 15
url: /es/net/ifc-properties/
---

## Visión general

El soporte de propiedades IFC es una función de Aspose.3D que permite a los desarrolladores leer conjuntos de propiedades y cantidades de elementos definidos en archivos IFC. Estas propiedades se almacenan en las entidades `IFCPROPERTYSET` y `IFCELEMENTQUANTITY` y se accede a ellas mediante el método `A3DObject.GetProperty`.

## ¿Qué es el soporte de propiedades IFC?

En el esquema IFC, los elementos de construcción pueden tener conjuntos de propiedades asociados (`IFCPROPERTYSET`) y cantidades de elementos (`IFCELEMENTQUANTITY`). Aspose.3D los mapea a una interfaz de propiedad genérica, expuesta mediante `A3DObject.GetProperty(string propertyName)`. Esto permite leer valores como la resistencia al fuego, la transmitancia térmica o las cantidades de material directamente del modelo 3D.

## ¿Por qué usar el soporte de propiedades IFC?

* Acceder a datos semánticos ricos sin analizar manualmente el archivo IFC.
* Habilitar procesos posteriores como estimación de costos, verificación de cumplimiento o exportación de datos.
* Combinar información geométrica y no geométrica en un único flujo de trabajo.

## Leer propiedades IFC

Cargue el archivo IFC, recorra la jerarquía de nodos y lea las propiedades de un elemento:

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

Para el archivo de ejemplo la salida es, por ejemplo:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Los elementos estructurales también llevan propiedades de dimensiones — por ejemplo, `ifc:Length` de una viga de esta muestra se lee `82.5`.

### Leer una propiedad por nombre

`GetProperty` devuelve directamente el valor de la propiedad, o `null` cuando no existe. Para comprobar primero la existencia, use la colección de propiedades:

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

### Notas

* Los nombres de propiedades definidos en un archivo IFC llevan el prefijo `ifc:` para evitar conflictos con las propiedades nativas.
* Los nombres de propiedades distinguen mayúsculas y deben coincidir con los nombres definidos en el archivo IFC.
* `GetProperty` devuelve un `object`; conviértalo al tipo apropiado (por ejemplo, `double`, `string`) según sea necesario.
* Este ejemplo muestra la lectura de propiedades desde un `Node`; sin embargo, cualquier descendiente de `A3DObject` puede usar `GetProperty`.
