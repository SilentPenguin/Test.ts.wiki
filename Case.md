The `Case` class is primarily intended to be extended and acts as the base class to manage all your tests in a single use-case. Each case can contain more than one test, but tests should be related. Tests can be marked with the [@test](./Test) decorator. Case also contains two functions to override, `before` and `after`, which enable you to initialise prior to a test, and clean up after a test has completed.

### Overrides

| Method        | Description                                               |
|---------------|-----------------------------------------------------------|
| `before(): void` | An action to perform before each test function is called. |
| `after(): void` | An action to perform on the completion of a test.       |

### Properties

| Property                | Description                                     |
|-------------------------|-------------------------------------------------|
| `name: string`          | Contains the name of this test set.             |

### Methods

| Method                  | Description                                     |
|-------------------------|-------------------------------------------------|
| `run(): boolean` | Runs all tests for this case. Returns true if all tests pass. |
| `result(): IResult[]`   | Returns the results of all tests.               |

### Example Usage

```Typescript
class MyTestOfSomething extends Test.Case
{
    something: Connection;

    before(): void {
        this.something = new Connection();
        this.something.connect()
    }

    after(): void {
        this.something.disconnect();
    }

    @test
    Something(): void {
        Assert.that(this.something).is.defined();
    }

    @test.must.fail
    SomethingElse(): void {
        Assert.that(this.something).is.not.defined();
    }

    @skip
    @test
    Skipped(): void {
        Assert.that(false).is.true();
    }
}
```