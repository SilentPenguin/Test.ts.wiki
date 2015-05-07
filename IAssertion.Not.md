### not

```Typescript
.not: IAssertion;
```

Returns an object which reverses the effect of the IAssertion, any pass will now fail, and any fail will now pass.

```Typescript
var item: number = 5;
var items: number = [5, 4];
Assert.that(item).is.not.equal.to(4); //passes
Assert.that.all(items).are.not.equal.to(5); //fails
Assert.that.any(items).are.not.equal.to(5); //passes
```