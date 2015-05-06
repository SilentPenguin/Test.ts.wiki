### Test

```typescript
@test
```

Marks a method within a [`Test.Case`](./Case) as a test.

```typescript
class MyTestCase extends Test.Case {
    @test
    test(){ }
}
```

### Test Must Pass

```typescript
@test.must.pass
```

Marks a method within a [`Test.Case`](./Case) as a test. Additionally, this test cannot be skipped.

```typescript
class MyTestCase extends Test.Case {
    @test.must.pass
    test(){ }
}
```

### Test Must Fail
```typescript
@test.must.fail
```

Marks a method within a [`Test.Case`](./Case) as a test. For this test a pass will be treated as a fail, a fail treated as a pass, and a skip will be treated as a fail.

```typescript
class MyTestCase extends Test.Case {
    @test.must.fail
    test(){ }
}
```