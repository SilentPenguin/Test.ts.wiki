The `Test.State` Enum contains the current state of a test result.

### Values

| Value  | Description                                                                      |
|--------|----------------------------------------------------------------------------------|
| `none` | This state is the default, and appears prior to running a test.                  |
| `pass` | This state indicates that the test has been run, and did not throw an exception. |
| `fail` | This state indicates that the test has been run, and threw an exception.         |
| `skip` | This state indicates that this test was not run.                                 |