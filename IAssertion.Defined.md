### Defined

```Typescript
defined(): void;
```

Assesses whether the assigned the values provided to the assertion are defined. Throws an exception if this is not the case.

```Typescript
var item: number;
var items: number = [5, null];
Assert.that(item).is.null(); //fails
Assert.that.any(items).are.null(); //passes
Assert.that.all(items).are.null(); //passes
```