# PATCH
- In Spring Boot, `@PatchMapping` is an annotation used in REST controllers to handle HTTP PATCH requests. 
- The PATCH method is designed for making **partial updates** to a resource, as opposed to PUT, which typically replaces the entire resource.
- In a PATCH request, you receive a partial object (DTO) in the request body, identify which fields are present, and update only those fields in the entity.

The typical pattern to process a PATCH request may look like this:
```java
@PatchMapping("/employees/{id}")
public ResponseEntity<EmployeeDTO> updateEmployeePartially(
        @PathVariable Long id,
        @RequestBody EmployeeDTO employeeDTO) {
    EmployeeEntity employee = employeeService.findById(id);
    if (employeeDTO.getName() != null) {
        employee.setName(employeeDTO.getName());
    }
    // ... check and update other fields as needed
    employeeService.save(employee);
    EmployeeDTO updatedDTO = modelMapper.map(employee, EmployeeDTO.class);
    return ResponseEntity.ok(updatedDTO);
}
```
## Using JAVA's [[Reflection API]]
- Java provides reflection API to dynamically inspect and update the fields at runtime based on the incoming data from the PATCH request.
- It is especially useful for partial updates.

**How reflection works for PATCH?**
- The PATCH request typically sends a map of field names and new values (such as, `{"name": "newName"}`).
- Using reflection, the program iterates over each entry in the map.
- For each field name, it will find a corresponding field in the target entity class.
- It will set the new value on the entity instance, even if the field is private.

This process is called "inversely updating" because you are updating the entity's fields based on the keys and values supplied by the client, rather than having a predefined DTO or setter method for each possible field.

**For example;**
```java
@PatchMapping("/{id}")
public ResponseEntity<?> patchEntity(@PathVariable Long id, @RequestBody Map<String, Object> updates) {
    Entity entity = repository.findById(id);
    updates.forEach((key, value) -> {
        Field field = ReflectionUtils.findField(Entity.class, key);
        if (field != null) {
            ReflectionUtils.makeAccessible(field);
            ReflectionUtils.setField(field, entity, value);
        }
    });
    repository.save(entity);
    return ResponseEntity.ok(entity);
}
```
In the above code,
- `ReflectionUtils.findField` locates the field by name.
- `ReflectionUtils.makeAccessible` allows modification of private fields.
- `ReflectionUtils.setField` sets the new value on the entity instance.

### How Reflection Is Used To Perform Patch Operation
1. **Finding fields by name:**
```java
Field field = ReflectionUtils.findField(Entity.class, key);
```
- For each entry in the `updates` map, it tries to find a field in the `Entity` class whose name matches the key (the property to update).
- Normally, you access fields by writing code like `entity.setName("foo")`. 
- Here, you don’t know which field will be updated at compile time, so you use reflection to look up the field by name at runtime.

2. **Making fields accessible:**
```java
ReflectionUtils.makeAccessible(field);
```
- If the field is private or protected, this call allows you to access it anyway.
- Reflection can bypass Java’s normal access checks, letting you read or write private fields. 
- This is necessary for frameworks or generic code that needs to work with fields regardless of their visibility.

3. **Setting field values dynamically:**
```java
ReflectionUtils.setField(field, entity, value);
```
- Sets the value of the field on the `entity` object to the value provided in the map.
- Instead of calling a setter method directly, you use reflection to set the field’s value, even if you don’t know the field’s name or type at compile time.

**Considerations:**
- **Type Safety:** Reflection does not check types at compile time, which can lead to runtime errors if types mismatch.
- **Security:** Care must be taken to avoid updating sensitive or restricted fields.
- **Performance:** Reflection is slower than direct method calls, but usually acceptable for typical API usage.
### Example Usage
```java
public EmployeeDTO patchEmployeeById(Long employeeId, Map<String, Object> updates) {  
    boolean exists = isExistsById(employeeId);  
    if(!exists) return null;  
  
    EmployeeEntity employeeEntity = employeeRepository.findById(employeeId).get();  
    updates.forEach((field, value) -> {  
        Field fieldToBeUpdated = ReflectionUtils.findField(EmployeeEntity.class, field);  
        fieldToBeUpdated.setAccessible(true);  
        ReflectionUtils.setField(fieldToBeUpdated, employeeEntity, value);  
    });  
  
    return modelMapper.map(employeeRepository.save(employeeEntity), EmployeeDTO.class);  
}
```
The provided method enables **partial updates** to an `EmployeeEntity` using a map of field names and values, leveraging Java reflection through Spring's `ReflectionUtils`.

**Code explanation:**
1. **Check existence:** The method first checks if an employee with the given `employeeId` exists using `isExistsById(employeeId)`. If not found, returns `null` immediately.
2. **Fetch the entity:** If the employee exists, it retrieves the `EmployeeEntity` from the repository.
3. **Iterate over updates:** For each entry in the `updates` map (where the key is a field name and the value is the new value to set):
	- **Find the field:** `Field fieldToBeUpdated = ReflectionUtils.findField(EmployeeEntity.class, field);`
	- **Make field accessible:** `fieldToBeUpdated.setAccessible(true);`
	- **Update (Set) the field value:** `ReflectionUtils.setField(fieldToBeUpdated, employeeEntity, value);`
4. **Save and map to DTO:** After all updates are applied, the modified entity is saved back to the repository. The updated entity is then mapped to an `EmployeeDTO` using `modelMapper` and returned.

