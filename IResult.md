`IResult` contains results for a test. These results can be accessed using the `results(): IResult[]` method found on `Test.Case` and `Test.Set`. IResult exposes several properties which contain various details about the run result of each test.

### Properties

| Property          | Description                                                |
|-------------------|------------------------------------------------------------|
| `path: string`    | Contains the object path to the discovered test fixture, relative to the object `results()` was called on |
| `state: State`    | The current state of the result, see [`State`](./State).   |
| `message: string` | The message contained on the exception thrown by the test. |