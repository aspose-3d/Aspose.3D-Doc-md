---
title: "Поддержка групп IFC"
type: docs
linkTitle: "Поддержка групп IFC"
description: "Эта страница документации демонстрирует, как читать семантическую иерархию из IFC-файла с помощью Aspose.3D for .NET."
weight: 14
url: /ru/net/ifc-group/
---

# Поддержка групп IFC

## Обзор

Группы IFC — новая функция Aspose.3D, позволяющая разработчикам работать с семантическими группами, определёнными в IFC-файлах. В отличие от традиционной геометрической иерархии, группа IFC предоставляет способ представления строительных элементов с осмысленной группировкой, обеспечивая более богатое извлечение и обработку данных.

## Что такое группа IFC?

В формате IFC (Industry Foundation Classes) группы используются для создания семантической иерархии, объединяющей связанные сущности (например, стены, двери) под общим идентификатором. Aspose.3D раскрывает эти группы через класс `Group`, предоставляя доступ к имени группы, семантической информации и дочерним узлам.

## Зачем использовать группы IFC?

Группы IFC добавляют семантический контекст к otherwise чисто геометрическому графу сцены, облегчая запрос, фильтрацию и обработку строительных элементов по их реальному смыслу. Это упрощает извлечение конкретных строительных компонентов, применение переопределений материалов или создание подробных отчётов.

## Доступ к информации о группах

После загрузки IFC-файла группы хранятся в `Library` сцены — переберите её и проверьте имя каждой группы, подгруппы и связанные узлы:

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

## Пример кода

Следующий сквозной пример загружает IFC-файл и печатает семантическую иерархию — сначала группы верхнего уровня, затем их вложенные подгруппы:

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

Для экспортированного из Revit примера проекта это печатает структуру групп модели, например:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

Загрузка IFC-файлов требует действующей лицензии — при пробном ограничении загрузчик выбрасывает `TrialException`.

{{% /alert %}}
