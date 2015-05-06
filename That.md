### That
```Assert.that<T>(item: T) : IValueAssertion<T>```

This object is the hook in for the library, one of two main ways to create an assertion context. Typically, it's usage would look like:
```typescript
var item: number = 5;
Assert.that(item);
```

### That All

```Assert.that.all<T>(items: T[]) : ISetAssertion<T>```

This method allows you to create an assertion context for arrays. All the items passed must match any assertion made.

```typescript
var items: number[] = [1,3,4,6];
Assert.that.all(items);
```

### That Any

```Assert.that.any<T>(item: T[]) : IValueAssertion<T>```

This method allows you to create an assertion context for arrays. Only one item must match any assertion made.

```typescript
var items: number[] = [1,3,4,6];
Assert.that.any(items);
```