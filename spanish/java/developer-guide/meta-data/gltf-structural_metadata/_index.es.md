---
title: "Ejemplo de metadatos estructurales glTF"
type: docs
linkTitle: "Metadatos estructurales glTF"
description: "Esta página de documentación demuestra cómo leer metadatos estructurales de un archivo glTF usando Aspose.3D for Java."
weight: 11
url: /es/java/gltf-structural-metadata/
---

# Leer metadatos estructurales de archivos glTF

Este ejemplo demuestra cómo leer metadatos estructurales de un archivo glTF que contiene la extensión EXT_structural_metadata usando la API de Aspose.3D.

## Explicación del código

El siguiente código Java carga una escena glTF con metadatos estructurales, luego lee y muestra información sobre las tablas de propiedades y sus propiedades:

{{< highlight "java" >}}
// Load glTF scene with EXT_structural_metadata from file
Scene scene = Scene.fromFile("ComplexTypes.gltf");

// Load structural metadata from scene
StructuralMetadata metadata = StructuralMetadata.from(scene);
System.out.println("Dumping structural metadata from input glTF file:");

// Iterate through all property tables in the metadata
for (StructuralMetadata.PropertyTable propTable : metadata.getPropertyTables()) {
    // Get the meta class of the property table
    System.out.println("Property Table " + propTable.getName() + ", type name : "
            + propTable.getMetaClass().getName());

    // Iterate through all properties defined in the meta class
    for (StructuralMetadata.Property propertyDefinition : propTable.getMetaClass().getProperties()) {
        // Get the property data defined in EXT_structural_metadata
        Object property = propTable.getValues().containsKey(propertyDefinition.getName())
                ? propTable.getValues().get(propertyDefinition.getName()) : null;

        // Dump the property name, type and value
        System.out.println(propertyDefinition.getName() + " : " + propertyDefinition.getType() + " = " + property);
    }
}
{{< /highlight >}}

Para la muestra `ComplexTypes.gltf` — que ejercita los tipos de propiedades de la extensión: matriz, booleano, cadena y enumeración — esto imprime:

```
property tables: 1
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : class [B = [B@...
example_fixed_length_ARRAY_BOOLEAN : class [Z = [Z@...
example_variable_length_ARRAY_STRING : class [Ljava.lang.String; = [...
example_fixed_length_ARRAY_ENUM : class [Ljava.lang.Enum; = [...
```

## Conceptos clave

### Metadatos estructurales
- La clase `StructuralMetadata` proporciona acceso a los metadatos definidos en la extensión EXT_structural_metadata
- `StructuralMetadata.from(scene)` lee los datos de la extensión adjuntos a una escena cargada; `attach(scene)` los escribe de vuelta
- La extensión también expone los mapas de esquema `getClasses()` y `getEnums()` del archivo

### Tablas de propiedades
- Representadas por la clase `StructuralMetadata.PropertyTable`
- Cada tabla tiene:
  - un nombre
  - una metaclase que define la estructura
  - un mapa `getValues()` que contiene los datos reales de las propiedades

### Metaclases
- Definidas por la clase `StructuralMetadata.ClassType`
- Describen la estructura de una tabla de propiedades
- Contienen una colección de definiciones de propiedades
- Cada definición especifica:
  - el nombre de la propiedad
  - el tipo de la propiedad
  - otros atributos de metadatos

### Acceso a las propiedades
- Las propiedades se acceden a través del mapa `getValues()` de una tabla de propiedades
- La clave es el nombre de la propiedad tal como se define en la metaclase
- Los valores se entregan como arreglos Java tipificados (byte[], boolean[], String[], EnumValue[]) para las propiedades de tipo matriz

Este ejemplo demuestra cómo se puede usar Aspose.3D para leer y procesar metadatos estructurales de archivos glTF, permitiendo a los desarrolladores acceder a la rica información semántica almacenada junto con la geometría 3D.
