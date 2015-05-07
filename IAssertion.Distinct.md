### Distinct From

```Typescript
distinct.from(value: T): void;
```

Compares the value or values provided to the assertion, with the value given in the function call using the `!==` operator. Throws an exception if this is not the case.

```Typescript
var item: number = 5;
var items: number[] = [5, 5];
Assert.that(item).is.distinct.from(4); //passes
Assert.that.all(items).are.distinct.from(5); //fails
Assert.that(items).is.distinct.from([5, 5]); //passes
```