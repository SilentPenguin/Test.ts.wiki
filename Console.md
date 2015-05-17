```typescript
new Report.Console(set: Test.IContainer);
```

Prints the results of a test to the console.

###Properties
| Property               | Description                                             |
|------------------------|---------------------------------------------------------|
| include: Test.State[]  | Specifies which type of test result should be included. This includes all tests by default. | 

###Methods
| Method    | Description                             |
|-----------|-----------------------------------------|
| run()     | runs the test, outputting a result      | 
| output()  | outputs a result without running a test |

```typescript
var reporter = new Report.Console(new MyTests);
reporter.include = [Test.State.fail]; //only displays failed tests in detail
reporter.run();
```
