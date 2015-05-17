```typescript
new Report.Console(set: Test.IContainer);
```

Returns a string containing embedded style formatting suitable for inserting into an email, or onto a webpage.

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
var output = new Report.Email(new MyTests).run();
```