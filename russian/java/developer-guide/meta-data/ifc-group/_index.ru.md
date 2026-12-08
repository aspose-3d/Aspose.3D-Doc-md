---
title: "Поддержка групп IFC"
type: docs
linkTitle: "Поддержка групп IFC"
description: "Эта страница документации демонстрирует, как читать семантическую иерархию из IFC-файла с помощью Aspose.3D for Java."
weight: 14
url: /ru/java/ifc-group/
---

# Поддержка групп IFC

## Обзор

Группы IFC — это функциональность Aspose.3D, позволяющая разработчикам работать с семантическими группами, определенными в IFC-файлах. В отличие от традиционной геометрической иерархии, группы IFC предоставляют способ представления строительных элементов с осмысленной группировкой, что дает более богатое извлечение и обработку данных.

## Что такое группа IFC?

В формате IFC (Industry Foundation Classes) группы используются для создания иерархии на основе семантики, объединяющей связанные сущности (например, стены, двери) под общим идентификатором. Aspose.3D раскрывает эти группы через класс `Group`, предоставляя доступ к имени группы, семантической информации и дочерним узлам.

## Зачем использовать группы IFC?

Использование групп IFC добавляет семантический контекст в и без того чисто геометрический граф сцены, упрощая запрос, фильтрацию и обработку строительных элементов по их реальному смыслу. Это упрощает такие задачи, как извлечение конкретных строительных компонентов, применение переопределений материалов или формирование детальных отчетов.

## Доступ к информации о группах

После загрузки IFC-файла группы хранятся в `Library` сцены — пройдитесь по ней и изучите имя каждой группы, ее подгруппы и связанные узлы:

{{< highlight "java" >}}
// Load an IFC file
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

// Iterate over groups
for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group) {
        Group group = (Group) obj;
        System.out.println("Group Name: " + group.getName());
        System.out.println(" Sub Groups: " + group.getGroups().size());
        System.out.println(" Associated Nodes: " + group.getNodes().size());
    }
}
{{< /highlight >}}

## Пример кода

Следующий сквозной пример загружает IFC-файл и печатает семантическую иерархию — сначала группы верхнего уровня, затем их вложенные подгруппы. Рекурсивный метод печати — это метод вашего класса:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group && ((Group) obj).getParent() == null) {
        printGroup((Group) obj, "");
    }
}
{{< /highlight >}}

с рекурсивным методом печати, определенным рядом:

{{< highlight "java" >}}
void printGroup(Group group, String indent) {
    System.out.println(indent + group.getName() + " (nodes: " + group.getNodes().size() + ")");
    for (Group child : group.getGroups()) {
        printGroup(child, indent + "  ");
    }
}
{{< /highlight >}}

Для примера проекта, экспортированного из Revit, печатается структура групп модели, например:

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
