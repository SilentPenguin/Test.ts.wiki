### Different From

```Typescript
different.from(value: T): void;
```

Compares the value or values provided to the assertion, with the value given in the function call using the `!=` operator. Throws an exception if this is not the case.

```Typescript
var item: number = 5;
var items: number[] = [5, 5];
Assert.that(item).is.different.from(4); //passes
Assert.that.all(items).are.different.from(5); //fails
Assert.that(items).is.different.from([5, 5]); //passes
```