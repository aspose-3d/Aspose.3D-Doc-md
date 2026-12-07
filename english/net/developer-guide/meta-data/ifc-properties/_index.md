---
title: "IFC Property Support"
type: docs
linkTitle: "IFC Property Support"
description: "This documentation page demonstrates how to read properties from an IFC file using Aspose.3D for .NET."
weight: 15
url: /net/ifc-properties/
---

## Overview

IFC Property Support is a feature in Aspose.3D that allows developers to read property sets and element quantities defined in IFC files. These properties are stored in `IFCPROPERTYSET` and `IFCELEMENTQUANTITY` entities and can be accessed through the `A3DObject.GetProperty` method.

## What is IFC Property Support?

In the IFC schema, building elements can have associated property sets (`IFCPROPERTYSET`) and element quantities (`IFCELEMENTQUANTITY`). Aspose.3D maps these to a generic property interface, exposing them via `A3DObject.GetProperty(string propertyName)`. This enables retrieval of values such as fire rating, thermal transmittance, or material quantities directly from the 3D model.

## Why Use IFC Property Support?

* Access rich semantic data without parsing the IFC file manually.
* Enable downstream processes such as cost estimation, compliance checking, or data export.
* Combine geometric and non-geometric information in a single workflow.

## Reading IFC Properties

Load the IFC file, walk the node hierarchy and read the properties of an element:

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

For the sample file this prints, for example:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Structural members also carry dimension properties — for example `ifc:Length` reads back as `82.5` on one beam of this sample.

### Reading a Property by Name

`GetProperty` returns the property's value directly, or `null` when the property does not exist. To check for existence first, use the property collection:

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

* Property names defined in an IFC file are prefixed with `ifc:` to avoid conflicts with native properties.
* Property names are case-sensitive and must match the names defined in the IFC file.
* `GetProperty` returns an `object`; cast to the appropriate type (e.g., `double`, `string`) as needed.
* This sample code demonstrates retrieving properties from `Node`; however, any descendant of `A3DObject` can use `GetProperty`.
