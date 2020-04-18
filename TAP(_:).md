# TAP(\_:)

Runs the specified tests and prints the results in TAP format.

``` swift
public func TAP(_ tests: [Test]) throws
```

## Parameters

  - tests: The tests to run.

## Throws

If any tests throw an error that isn't `BailOut` or `Directive`.
