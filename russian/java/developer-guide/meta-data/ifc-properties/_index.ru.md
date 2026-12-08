---
title: "Поддержка свойств IFC"
type: docs
linkTitle: "Поддержка свойств IFC"
description: "Эта страница документации демонстрирует, как читать свойства из IFC-файла с помощью Aspose.3D for Java."
weight: 15
url: /ru/java/ifc-properties/
---

## Обзор

Поддержка свойств IFC — это функциональность Aspose.3D, позволяющая разработчикам читать наборы свойств и количества элементов, определенные в IFC-файлах. Эти свойства хранятся в сущностях `IFCPROPERTYSET` и `IFCELEMENTQUANTITY` и доступны через метод `A3DObject.getProperty`.

## Что такое поддержка свойств IFC?

В схеме IFC строительные элементы могут иметь связанные наборы свойств (`IFCPROPERTYSET`) и количества элементов (`IFCELEMENTQUANTITY`). Aspose.3D отображает их в универсальный интерфейс свойств, раскрывая через `A3DObject.getProperty(String propertyName)`. Это позволяет извлекать значения вроде предела огнестойкости, теплопроводности или количества материала прямо из 3D-модели.

## Зачем использовать поддержку свойств IFC?

* Доступ к богатым семантическим данным без ручного разбора IFC-файла.
* Поддержка последующих процессов, таких как оценка стоимости, проверка соответствия или экспорт данных.
* Объединение геометрической и негеометрической информации в едином рабочем процессе.

## Чтение свойств IFC

Загрузите IFC-файл, пройдитесь по иерархии узлов и прочитайте свойства элемента:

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

Для примера файла печатается, например:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Конструктивные элементы также несут свойства размеров — например, `ifc:Length` на одной из балок этого примера читается как `82.5`.

### Чтение свойства по имени

`getProperty` возвращает значение свойства напрямую или `null`, если свойство не существует. Чтобы сначала проверить существование, используйте коллекцию свойств:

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

### Примечания

* Имена свойств, определенные в IFC-файле, имеют префикс `ifc:` во избежание конфликтов с собственными свойствами.
* Имена свойств чувствительны к регистру и должны точно совпадать с именами, определенными в IFC-файле.
* `getProperty` возвращает `Object`; при необходимости приведите к нужному типу (например, `Double`, `String`).
* Этот пример демонстрирует чтение свойств из `Node`; однако любой потомок `A3DObject` может использовать `getProperty`.
