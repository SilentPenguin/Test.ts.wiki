### skip

```typescript
@skip
```

Marks that a given [test](./Test) should be skipped.

```typescript
class MyTestCase extends Test.Case {
    @test
    @skip
    test(){ }
}
```

### skip because

```typescript
@skip.because(reason: string)
```

Marks that a given [test](./Test) should be skipped. Includes a reason string to be included in the test results.

```typescript
class MyTestCase extends Test.Case {
    @test
    @skip.because("this test is not valid")
    test(){ }
}
```

### skip if

```typescript
@skip.if(value: boolean)
```

Marks that a given [test](./Test) should be skipped if the value passed is true.

```typescript
class MyTestCase extends Test.Case {
    @test
    @skip.if($ != null)
    test(){ }
}
```

### skip if because

```typescript
@skip.if(value: boolean).because(reason: string)
```

Marks that a given [test](./Test) should be skipped if the value passed is true. Includes a reason string to be included in the test results.

```typescript
class MyTestCase extends Test.Case {
    @test
    @skip.if($ != null).because("this test is not valid")
    test(){ }
}
```