**Official Documentation:** [User Manual for Model Mapper](https://modelmapper.org/user-manual/)
# Object Mapping
- Applications often contain various similar but different object models, where the data in the two models are similar but the structure and the concerns of the models are different.
- Object mapping makes it easier to convert one model to another, allowing the models to remain segregated.
## Model Mapper
- Model Mapper is a library used for automatic object mapping.
- It automatically determines how one object maps to another, based on conventions, while providing simple, refactoring-safe API for handling specific use cases.

**Key features:**
- **Intelligent:** It analyzes object model to determine how data should be mapped. There's no manual mapping needed.
- **Refactoring safe:** It provides a simple, fluent mapping API for handling special use cases. The API is type-safe and refactoring-safe, using actual code rather than string references to map properties and values.
- **Convention-based:** Model Mapper uses conventions to determine how properties and values are mapped to each other. Users can create custom conventions or use one of the supplied conventions.
- **Extensible:** It supports integration with any type of data model, from Java Beans to JSON trees.

# map()
- The **map** method in `ModelMapper` is used to convert an object of one type (the source) into another type (the destination).
- When you call `modelMapper.map(source, DestinationClass.class)`, `ModelMapper` analyzes the source and destination types to determine which properties match, using a convention-based approach (matching property names and compatible types).
- If a custom `TypeMap` or `Converter` exists for the specific types, `ModelMapper` uses those rules. Otherwise, it creates a new `TypeMap` and maps properties according to implicit matches (by property name and type).

**For example,** to convert an entity to DTO, we can use:
```java
EmployeeDTO employeeDTO = modelMapper.map(employeeEntity, EmployeeDTO.class);
```
This creates a new `EmployeeDTO` and copies matching properties from the `employeeEntity` object.

**Custom Mapping:**
 If the default mapping isn't sufficient (for example, if property names differ), you can define explicit mappings using a `PropertyMap` or configure `ModelMapper` further
 