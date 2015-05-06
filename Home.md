# Using Test.ts

## Including

To access Test.ts, you just need to include [Test.ts](/SilentPenguin/Test.ts/blob/master/Test.ts/Test.ts) somewhere into your project.

To make assertions, you will also need [Assert.ts](/SilentPenguin/Test.ts/blob/master/Test.ts/Assert.ts). Otherwise you will need to bring your own solution, that throws exceptions.

Then you can easily import it into your typescript code as required, and reference it in your pages in the normal way.

## Getting Started
### Writing a test case
Creation of a group of tests begins with your own class definition. This class must inherit [`Test.Case`](./Case).

```typescript
class TestSet extends Test.Case { }
```
During construction [`Test.Case`](./Case) will discover any tests contained within your class, along with a `before` and `after` function. Tests that will be discovered are marked with the [`@test`](./Test) decorator.

```typescript
class TestSet extends Test.Case {
    before(): void { }
    after(): void { }
    @test
    myTest(): void { }
}
```

`before` is used to specify an action to perform prior to each test. `after` allows for any cleanup after your test. Both are optional. Constructors are not recommended, as tests cannot access the shared scope of a test case directly via `this`.

### Using Assertions

Assert.ts provides easy to read assertions for you to use within your tests. These assertions throw an exception when not valid. You may use another source for assertions, since [`Test.Case`](./Case) will fail any test that does not throw an exception.

`Assert.that` is the main inroad into asserting with Assert.ts. The [`that`](./That) object is a callable, which returns an [IAssertion](./IAssertion). Similarly, [`that`](./That) also contains a few base functions which allow for the creation of assertions over sets of items.

# How Test.ts works
When the test case is run, each test will be called via a fixture. Within this fixture, a context for each test is created. This context will be passed to the `before`, test, and `after` functions in turn. In each of these steps, the context is passed as the `this` parameter.

The context for each test is created individually for each test. This helps to ensure tests are performed individually. However, this does not save you from static values and global state.

Each test is then wrapped up in a try catch that simply catches any exceptions thrown, and passes or fails the test based on that.