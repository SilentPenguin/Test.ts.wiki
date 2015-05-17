```typescript
new Report.Console(set: Test.IContainer);
```
Returns a string containing html text qualified with classes, rather than styles. No styles are included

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
document.body.innerHtml = new Report.Html(new MyTests).run();
```