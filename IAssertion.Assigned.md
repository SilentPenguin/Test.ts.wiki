### Assigned

```Typescript
assigned(): void;
```

Assesses whether assigned the values provided to the assertion are assigned. Throws an exception if this is not the case.

```Typescript
var item: number = null;
var items: number[] = [5, item];
Assert.that(item).is.assigned(); //fails
Assert.that.any(items).are.assigned(); //passes
Assert.that.all(items).are.assigned(); //fails
```