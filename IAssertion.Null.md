### Null

```Typescript
null(): void;
```

Assesses whether the assigned the values provided to the assertion are null. Throws an exception if this is not the case.

```Typescript
var item: number = null;
var items: number[] = [5, item];
Assert.that(item).is.null(); //passes
Assert.that.any(items).are.null(); //passes
Assert.that.all(items).are.null(); //fails
```