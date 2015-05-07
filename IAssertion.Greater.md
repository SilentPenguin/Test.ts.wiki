### Greater Than

```Typescript
greater.than(value: T): void;
```

Compares the value or values provided to the assertion, with the value given in the function call using the `>` operator, with the item passed in `than` appearing on the right. Throws an exception if this is not the case.

```Typescript
var item: number = 5;
var items: number[] = [5, 5];
Assert.that(item).is.greater.than(4); //fails
Assert.that.any(items).are.greater.than(5); //fails
Assert.that.all(items).are.greater.than(6); //passes
```