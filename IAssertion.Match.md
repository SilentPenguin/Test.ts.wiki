### Match Expression

```Typescript
match.expression(regex: RegExp): void;
```

Assesses weither the values provided to the assertion match the given regular expression. Throws an exception if this is not the case.

```Typescript
var item: string = "pass";
var items: string[] = ["pass", "fail"];
Assert.that(item).is.match.expression(/pass/); //passes
Assert.that.all(items).are.match.expression(/pass/); //fails
Assert.that.any(items).are.match.expression(/pass/); //passes
```

### Match Test

```Typescript
match.test(func: IFilter<T>): void;
```

Assesses weither the values provided to the assertion for the given function return true. Throws an exception if this is not the case.

`IFilter<T>` accepts the `T` value of the item to be tested. The item index and array as a whole can also be included.

```Typescript
var item: boolean = true;
var items: boolean[] = [true, false];
Assert.that(item).is.match.test(value => value); //passes
Assert.that.all(items).are.match.test(value => value); //fails
Assert.that.any(items).are.match.test(value => value); //passes
```