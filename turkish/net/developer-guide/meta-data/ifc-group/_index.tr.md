---
title: "IFC grup desteği"
type: docs
linkTitle: "IFC grup desteği"
description: "Bu belgelendirme sayfası, Aspose.3D for .NET kullanarak bir IFC dosyasından anlamsal hiyerarşiyi okumayı gösterir."
weight: 14
url: /tr/net/ifc-group/
---

# IFC grup desteği

## Genel bakış

IFC grupları, geliştiricilerin IFC dosyalarında tanımlanan anlamsal gruplarla çalışmasını sağlayan Aspose.3D'de yakın zamanda kullanıma sunulan bir özelliktir. Geleneksel geometrik hiyerarşinin aksine, IFC grubu yapı elemanlarını anlamlı gruplandırma ile temsil etmenin bir yolunu sunar ve daha zengin veri çıkarımı ile işlemeye olanak tanır.

## IFC grubu nedir?

IFC (Industry Foundation Classes) formatında gruplar, ilgili varlıkları (ör. duvarlar, kapılar) ortak bir tanımlayıcı altında gruplayan anlamsal bir hiyerarşi oluşturmak için kullanılır. Aspose.3D bu grupları `Group` sınıfı üzerinden ortaya koyar ve grup adına, semantik bilgisine ve çocuk düğümlerine erişim sağlar.

## Neden IFC grupları kullanılır?

IFC grupları, aksi halde tamamen geometrik olan sahne grafiğine anlamsal bağlam ekleyerek yapı elemanlarını gerçek dünyadaki anlamlarına göre sorgulamayı, filtrelemeyi ve işlemeyi kolaylaştırır. Belirli yapı bileşenlerinin çıkarılması, malzeme geçersiz kılmalarının uygulanması veya ayrıntılı rapor oluşturma gibi görevleri basitleştirir.

## Grup bilgilerine erişim

Bir IFC dosyası yüklendikten sonra gruplar sahnenin `Library`'sinde saklanır — üzerinde dolaşın ve her grubun adını, alt gruplarını ve ilişkili düğümlerini inceleyin:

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

## Kod örneği

Aşağıdaki uçtan uca örnek bir IFC dosyası yükler ve anlamsal hiyerarşiyi yazdırır — önce üst düzey gruplar, sonra iç içe alt grupları:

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

Revit'ten dışa aktarılan bir örnek proje için bu, modelin grup yapısını yazdırır, örneğin:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

IFC dosyalarının yüklenmesi geçerli bir lisans gerektirir — deneme kısıtlaması altında yükleyici bir `TrialException` fırlatır.

{{% /alert %}}
