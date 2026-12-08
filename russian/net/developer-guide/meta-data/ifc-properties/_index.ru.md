---
title: "Поддержка свойств IFC"
type: docs
linkTitle: "Поддержка свойств IFC"
description: "Эта страница документации демонстрирует, как читать свойства из IFC-файла с помощью Aspose.3D for .NET."
weight: 15
url: /ru/net/ifc-properties/
---

## Обзор

Поддержка свойств IFC — функция Aspose.3D, позволяющая разработчикам читать наборы свойств и количества элементов, определённые в IFC-файлах. Эти свойства хранятся в сущностях `IFCPROPERTYSET` и `IFCELEMENTQUANTITY` и доступны через метод `A3DObject.GetProperty`.

## Что такое поддержка свойств IFC?

В схеме IFC строительные элементы могут иметь связанные наборы свойств (`IFCPROPERTYSET`) и количества элементов (`IFCELEMENTQUANTITY`). Aspose.3D отображает их на универсальный интерфейс свойств, раскрывая его через `A3DObject.GetProperty(string propertyName)`. Это позволяет считывать такие значения, как предел огнестойкости, теплопередачу или количество материала, прямо из 3D-модели.

## Зачем нужна поддержка свойств IFC?

* Доступ к богатым семантическим данным без ручного разбора IFC-файла.
* Поддержка последующих процессов: оценка стоимости, проверка соответствия, экспорт данных.
* Сочетание геометрической и негеометрической информации в одном рабочем процессе.

## Чтение свойств IFC

Загрузите IFC-файл, обойдите иерархию узлов и прочитайте свойства элемента:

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

Для файла-примера вывод, например, такой:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Несущие элементы также несут свойства размеров — например, `ifc:Length` одной из балок этого образца читается как `82.5`.

### Чтение свойства по имени

`GetProperty` возвращает значение свойства напрямую или `null`, если свойства не существует. Чтобы сначала проверить существование, используйте коллекцию свойств:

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

### Примечания

* Имена свойств, определённые в IFC-файле, имеют префикс `ifc:`, чтобы избежать конфликта с нативными свойствами.
* Имена свойств чувствительны к регистру и должны совпадать с именами, определёнными в IFC-файле.
* `GetProperty` возвращает `object`; приводите к нужному типу (например, `double`, `string`) при необходимости.
* Этот пример демонстрирует чтение свойств из `Node`; однако `GetProperty` может использовать любой потомок `A3DObject`.
