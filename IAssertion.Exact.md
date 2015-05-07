### Exact To

```Typescript
exact.to(value: T): void;
```

Compares the value or values provided to the assertion, with the value given in the function call using the `===` operator. Throws an exception if this is not the case.

```Typescript
var item: number = 5;
var items: number[] = [5, 5];
var object: any = { };
Assert.that(item).is.exact.to(4); //fails
Assert.that.all(items).are.exact.to(5); //passes
Assert.that(items).is.exact.to([5,5]); //fails
Assert.that(object).is.exact.to({}); //fails
Assert.that(object).is.exact.to(object); //passes
```