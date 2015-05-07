### False

```Typescript
false(): void;
```

Assesses whether the values provided to the assertion are false-sy. Throws an exception if this is not the case.

```Typescript
var item: number = 5;
var items: number[] = [5, 0];
Assert.that(item).is.false(); //fails
Assert.that.all(items).are.false(); //fails
Assert.that.any(items).are.false(); //passes
```