### Equal To

```Typescript
equal.to(value: T): void;
```

Compares the value or values provided to the assertion, with the value given in the function call using the `==` operator. Throws an exception if this is not the case.

```Typescript
var item: number = 5;
var items: number[] = [5, 5];
Assert.that(item).is.equal.to(4); //fails
Assert.that.all(items).are.equal.to(5); //passes
Assert.that(items).is.equal.to([5,5]); //fails
```