### Undefined

```Typescript
undefined(): void;
```

Assesses whether the assigned the values provided to the assertion are undefined. Throws an exception if this is not the case.

```Typescript
var item: number;
var items: number[] = [5, null];
Assert.that(item).is.undefined(); //passes
Assert.that.any(items).are.undefined(); //fails
Assert.that.all(items).are.undefined(); //fails
```