---
title: Leer información de animación de una escena 3D
type: docs
weight: 20
url: /es/net/read-animation-information-from-a-3d-scene/
description: "Aspose.3D for .NET permite inspeccionar los datos de animación de una escena 3D cargada: los clips de animación, los puntos de enlace que conectan propiedades con datos de curvas y los canales de fotogramas clave."
---

# **Leer información de animación de una escena 3D**
Cuando se carga una escena con animación desde FBX, glTF u otro formato compatible, Aspose.3D almacena los datos de animación como clips de animación. Cada clip contiene un árbol de nodos de animación; cada nodo de animación contiene puntos de enlace que conectan la propiedad de un objeto con datos de curvas de fotogramas clave, y cada punto de enlace expone un canal por componente de la propiedad animada: una propiedad `Vector3` como `Translation` normalmente tiene canales `X`/`Y`/`Z`.

# **Enumerar los canales de animación**
Este ejemplo de código carga una escena animada e imprime cada canal de animación con su número de fotogramas clave:

{{< highlight "csharp" >}}
// Load the 3D scene that contains animations
var scene = Scene.FromFile("PropertyToDocument.fbx");

// Walk over every animation clip and print the animated property channels
foreach (var clip in scene.AnimationClips)
{
    Console.WriteLine("Clip: {0}", clip.Name);
    foreach (var animation in clip.Animations)
    {
        foreach (var bindPoint in animation.BindPoints)
        {
            foreach (var channel in bindPoint.Channels)
            {
                var keyframes = channel.KeyframeSequence != null ? channel.KeyframeSequence.KeyFrames.Count : 0;
                Console.WriteLine("{0}.{1}: {2} keyframes", bindPoint.Name, channel.Name, keyframes);
            }
        }
    }
}
{{< /highlight >}}

# **Buscar las animaciones de una propiedad**
A partir de la versión 26.4, cada `Property` expone la colección `BindPoints` y el objeto `Owner`, por lo que puede averiguar qué canales de animación apuntan a una propiedad sin recorrer todo el árbol de clips:

{{< highlight "csharp" >}}
var scene = Scene.FromFile("PropertyToDocument.fbx");
// Enumerate the bind points that animate the properties of an object, e.g. a node's transform
var node = scene.RootNode.ChildNodes[0];
foreach (var property in node.Transform.Properties)
{
    foreach (var bindPoint in property.BindPoints)
    {
        Console.WriteLine("Property {0} is animated by bind point {1}", property.Name, bindPoint.Name);
    }
}
{{< /highlight >}}

Este ejemplo de código produce la siguiente salida para una escena cuyo nodo `cube1` tiene una propiedad `Translation` animada por fotogramas clave:

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
