- Java Streams API is a powerful tool to process sequences of data (such as collections, arrays, I/O channels) in a functional style.
- It allows you to perform operations like **filtering**, **mapping**, **reducing**, and **collecting** data, all while writing **concise, readable, and declarative code**.

**Stream:**
- A **Stream** is a sequence of elements (data), typically from a Collection, an array, or I/O channels.
- It does **not store data**; it **operates on the data** that it receives.
- Streams are **lazy**: they are not executed until a **terminal operation** is invoked.

**Functional style operations:**
- Operations like **filtering**, **mapping**, **sorting**, etc., are performed **functionally** (e.g., using lambdas).

**Pipelining:**
- You can chain multiple operations together (e.g., `filter()`, `map()`, `sort()`) in a pipeline.
- Operations are **intermediate** (i.e., they return a new Stream) or **terminal** (i.e., they produce a result, like `collect()`, `reduce()`).

**Lazy Evaluation:**
- Stream operations are lazy; they are only evaluated when a terminal operation is called.
- This allows for **efficient data processing** (especially when dealing with large datasets).

**Parallel Streams:**
- Streams can be processed **sequentially** or in **parallel**, enabling easier parallelism without explicit thread management.
- `parallelStream()` makes it easy to process data in parallel.
# Stream Interface
**Package:** `java.util.stream`
**Declaration:** `Interface Stream<T>`

**Official Doc:** [Streams API](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)
# Types Of Stream Operations
## Intermediate Operations (Lazy)
- Intermediate operations **return a new stream** and are not executed until a terminal operation is invoked. 
- These operations are **lazy**, meaning they are not computed until they are needed.

`filter()` - Filters elements based on a condition.
**For example;**
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);
List<Integer> evenNumbers = numbers.stream()
                                   .filter(n -> n % 2 == 0)
                                   .collect(Collectors.toList());
```
****
`map()` - Transforms each element of the stream.
**For example;**
```java
List<String> words = Arrays.asList("apple", "banana", "cherry");
List<Integer> wordLengths = words.stream()
                                 .map(String::length)
                                 .collect(Collectors.toList());
```
Here, `length()` of String class is being referenced. However, we can also use lambda expression for more clarity.
```java
List<String> words = Arrays.asList("apple", "banana", "cherry");
List<Integer> wordLengths = words.stream()
                                 .map(s -> s.length())
                                 .collect(Collectors.toList());
```
****
`distinct()` - Removes duplicate element from the stream.
**For example;**
```java
List<Integer> numbers = Arrays.asList(1, 2, 2, 3, 4, 4);
List<Integer> uniqueNumbers = numbers.stream()
                                     .distinct()
                                     .collect(Collectors.toList());
```
****
`sorted()` - Sorts the element of the stream.
**For example;**
```java
List<String> fruits = Arrays.asList("Banana", "Apple", "Cherry");
List<String> sortedFruits = fruits.stream()
                                  .sorted()
                                  .collect(Collectors.toList());
```
****
`peek()` - Allows for performing actions on the elements as they are processed (useful for debugging).
**For example;**
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
numbers.stream()
       .filter(n -> n % 2 == 0)
       .peek(n -> System.out.println("Filtered: " + n))
       .map(n -> n * 2)
       .forEach(System.out::println);
```
## Terminal Operations (Eager)
- Terminal operations **consume the stream** and produce a result or a side-effect. 
- They trigger the processing of the stream.

`forEach()` - Performs an action for each element of the stream.
**For example;**
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
numbers.stream().forEach(System.out::println);
```
****
`collect()` - Converts the stream into a Collection (such as List, Set, Map).
**For example;**
```java
List<String> fruits = Arrays.asList("Apple", "Banana", "Orange");
Set<String> fruitSet = fruits.stream()
                             .collect(Collectors.toSet());
```
****
`reduce()` - Reduces the elements of the stream into a single value using a binary operator.

**Syntax:**
`T reduce(T identity, BinaryOperator<T> accumulator)`
- It uses an identity value which represents the initial value.
- And an accumulator which is a lambda function (or method reference) that combines two elements into one.

**For example;**
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
int sum = numbers.stream()
                 .reduce(0, (a, b) -> a + b);  // Sum of elements
```
****
`count()` - Returns the count of element in the stream.
**For example;**
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
long count = numbers.stream().count();
```
****
`anyMatch()` / `allMatch()` / `noneMatch()` - Check if any/all/none elements match a given condition.
**For example;**
```java
boolean hasEvenNumber = numbers.stream()
                               .anyMatch(n -> n % 2 == 0);  // true
```
****
`findFirst()` / `findAny()` - Returns an Optional element (can be null) from the stream.
**For example;**
```java
Optional<Integer> firstEven = numbers.stream()
                                     .filter(n -> n % 2 == 0)
                                     .findFirst();
```
# Common Use Cases
## Filtering Data
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9);
List<Integer> evenNumbers = numbers.stream()
                                   .filter(n -> n % 2 == 0)
                                   .collect(Collectors.toList());

```
## Transforming Data
```java
List<String> names = Arrays.asList("John", "Alice", "Bob");
List<String> upperCaseNames = names.stream()
                                   .map(String::toUpperCase)
                                   .collect(Collectors.toList());
```
## Sorting Data
```java
List<String> fruits = Arrays.asList("Banana", "Apple", "Cherry", "Date");
List<String> sortedFruits = fruits.stream()
                                  .sorted()
                                  .collect(Collectors.toList());

```
## Aggregating Data (Reduce)
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
int sum = numbers.stream()
                 .reduce(0, Integer::sum);  // Sum of numbers
```
## Finding Elements
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
Optional<Integer> firstEven = numbers.stream()
                                     .filter(n -> n % 2 == 0)
                                     .findFirst();
```
# Parallel Streams
- Streams in Java can be processed in parallel, which can be very useful for large data sets, especially if you want to leverage multi-core processors.
- You can convert a stream to parallel by calling `.parallelStream()` instead of `.stream()`.

**Example of parallel stream:**
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
int sum = numbers.parallelStream()
                 .reduce(0, Integer::sum);  // Sum using parallel stream
```
- Parallel streams allow for **multi-threaded** execution of the stream pipeline. 
- However, they should be used with care since they can sometimes lead to **performance overhead** if the data is small or the operations are not thread-safe.