```typescript
new Report.String(set: Test.IContainer);
```

The output for this reporter is the same as console, however it will be added to a string, with line breaks.

###Properties
| Property               | Description                                             |
|------------------------|---------------------------------------------------------|
| include: Test.State[]  | Specifies which type of test result should be included. | 

###Methods
| Method    | Description                              |
|-----------|------------------------------------------|
| run()     | runs the test, outputting a result.      | 
| output()  | outputs a result without running a test. |

```typescript
var output = new Report.String(new MyTests).run();
```