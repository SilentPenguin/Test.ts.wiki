`Test.Set` is a collection of `Test.Set` and [`Test.Case`](./Case) objects, which can be run. For each item added, it's `run(): void` is called. Since add accepts both sets and cases, it can be used to structure your tests.

### Properties

| Property                | Description                                     |
|-------------------------|-------------------------------------------------|
| `name: string`          | Contains the name of this test set.             |

### Methods

| Method                  | Description                                     |
|-------------------------|-------------------------------------------------|
| `add(test: IRun): void` | Adds a test set, or test case to the set.       |
| `run(): boolean`        | Runs all tests contained in this set. Returns true if all tests pass. |
| `result(): IResult[]`   | Returns the results of all tests.               |