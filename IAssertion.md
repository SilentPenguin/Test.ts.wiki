```IAssertion<T>``` is the interface for which all possible assertions are attached.

When an assertion is made that fails, an `Error` object will be thrown. That error will contain a message that resembles the assertion attempted, for example: `Assert.that({"test":true}).is.equal.to(5)`

### Queries
Queryies are a mixture of properties and methods

| Action                       | Description                                                           |
|------------------------------|-----------------------------------------------------------------------|
| [not] (./IAssertion.Not)     | Reverses the assertion.                                               |
| [equal] (./IAssertion.Equal) | Compares an item using the `==` operator.                             |
| [exact] (./IAssertion.Exact) | Compares an item using the `===` operator.                            |
| [different] (./IAssertion.Different) | Compares an item using the `!=` operator.                     |
| [distinct] (./IAssertion.Equal) | Compares an item using the `!==` operator.                         |
| [greater] (./IAssertion.Greater) | Compares an item using the `>` operator.                          |
| [less] (./IAssertion.Less)   | Compares an item using the `<` operator.                              |
| [true] (./IAssertion.True)   | Checks that the item is true.                                         |
| [false] (./IAssertion.False) | Checks that the item is false.                                        |
| [assigned] (./IAssertion.Assigned) | Checks that the item has been assigned a value.                 |
| [null] (./IAssertion.Null)   | Checks that the item is null.                                         |
| [defined] (./IAssertion.Defined) | Checks that the item is not undefined.                            |
| [undefined] (./IAssertion.Undefined) | Checks that the item is undefined.                            |
| [match] (./IAssertion.Match) | Checks that the item matches a condition.                             |
