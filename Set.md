`Test.Set` is intended to be added to by extending it into your own classes. At construction, any sets and cases will be discovered on the object, and included. For each item added, it's `run(): boolean` is called. `Test.Set` can also be used a container, and new cases can be added using .add().

### Properties

| Property                | Description                                     |
|-------------------------|-------------------------------------------------|
| `name: string`          | The name for this test set.                     |

### Methods

| Method                  | Description                                     |
|-------------------------|-------------------------------------------------|
| `add(test: IRun): void` | Adds a test set, or test case to the set.       |
| `run(): boolean`        | Runs all tests contained in this set. Returns true if all tests pass. |
| `result(): IResult[]`   | Returns the results of all tests.               |

### Example

```typescript
class MyTestSet extends Test.Set
{
    testSomething: MyTestOfSomething = new MyTestOfSomething();
}

var myTests: Test.ISet = new MyTestSet();
myTests.add(new MyTestOfSomethingElse());

if (!myTests.run())
{
    alert("oh dear");
}
```
