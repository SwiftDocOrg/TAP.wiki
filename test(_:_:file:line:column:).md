# test(\_:\_:file:line:column:)

Creates a test from an expression that returns a Boolean value.

``` swift
public func test(_ body: @escaping @autoclosure () throws -> Bool, _ description: String? = nil, file: String = #file, line: Int = #line, column: Int = #column) -> Test
```

## Parameters

  - body: A closure containing the tested behavior, Return `true` to indicate successful execution or `false to indicate test failure. Throw a `Directive`to indicate how a test should be interpreted, or throw`BailOut\` to stop the execution of further tests.
  - description: A description of the tested behavior. `nil` by default.
  - file: The source code file in which this test occurs.
  - line: The line in source code on which this test occurs.
  - column: The column in source code at which this test occurs.

## Returns

A test.

# test(\_:\_:file:line:column:)

Creates a test from a closure that returns a Boolean value.

``` swift
public func test(_ body: @escaping () throws -> Bool, _ description: String? = nil, file: String = #file, line: Int = #line, column: Int = #column) -> Test
```

## Parameters

  - body: A closure containing the tested behavior, Return `true` to indicate successful execution or `false to indicate test failure. Throw a `Directive`to indicate how a test should be interpreted, or throw`BailOut\` to stop the execution of further tests.
  - description: A description of the tested behavior. `nil` by default.
  - file: The source code file in which this test occurs.
  - line: The line in source code on which this test occurs.
  - column: The column in source code at which this test occurs.

## Returns

A test.
