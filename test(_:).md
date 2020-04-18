# test(\_:)

Creates a test from a closure that produces an outcome.

``` swift
public func test(_ body: @escaping () -> Outcome) -> Test
```

## Parameters

  - body: A closure that produces an outcome for some tested behavior.

## Returns

A test.
