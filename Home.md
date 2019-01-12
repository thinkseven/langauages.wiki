Welcome to the langauages wiki!

Java
```java
var a = Optional.of(42);
var b = Optional.empty();

// orElse(0) returns 0 if the value of b is null
var c = a.get() * b.orElse(0);
```

C#
```C#
int? a = 42;
int? b = null;

// c will receive the null value
// because*is lifted and one of the operands are null
int? c = a * b;
```