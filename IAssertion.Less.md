### Less Than

```Typescript
less.than(value: T): void;
```

Compares the value or values provided to the assertion, with the value given in the function call using the `<` operator, with the item passed in `than` appearing on the right. Throws an exception if this is not the case.

```Typescript
var item: number = 5;
var items: number[] = [5, 4];
Assert.that(item).is.less.than(4); //passes
Assert.that.any(items).are.less.than(5); //passes
Assert.that.all(items).are.less.than(5); //fails
```