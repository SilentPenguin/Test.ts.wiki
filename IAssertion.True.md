### True

```Typescript
true(): void;
```

Assesses whether the values provided to the assertion are true-sy. Throws an exception if this is not the case.

```Typescript
var item: number = 5;
var items: number[] = [5, 0];
Assert.that(item).is.true(); //passes
Assert.that.all(items).are.true(); //fails
Assert.that.any(items).are.true(); //passes
```