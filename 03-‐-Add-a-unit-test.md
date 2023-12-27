|Unit test|Fuzz test|
|---|---|
|Input must be added by developer|Comes up with inputs for your code, and may identify edge cases|

In this section, you'll convert a unit test to fuzz test.

Fuzzing has limitations as well. In unit test, you could predict the expected outputs. In fuzz test, you can't.

However, there're a few properties of the Reverse function you can verify in a fuzz test:

1. Reverse a string twice resulting the original value.
2. The reversed string must be a valid UTF-8.

## Run test

```bash
go test -run=FuzzReverse -fuzz=Fuzz -v
```

- `-run=FuzzReverse` - run FuzzReverse only
- `-fuzz=Fuzz` - run FuzzReverse with fuzzing to see if any randomly generated inputs will cause a failure.
