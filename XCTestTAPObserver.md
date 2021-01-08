# XCTestTAPObserver

<dl>
<dt><code>canImport(XCTest)</code></dt>
<dd>

A custom test reporter that conforms to `XCTestObservation`.

``` swift
public class XCTestTAPObserver: NSObject
```

</dd>
</dl>

## Inheritance

`NSObject`, `XCTestObservation`

## Methods

### `testSuiteWillStart(_:)`

<dl>
<dt><code>canImport(XCTest)</code></dt>
<dd>

``` swift
public func testSuiteWillStart(_ testSuite: XCTestSuite)
```

</dd>
</dl>

### `testCaseDidFinish(_:)`

<dl>
<dt><code>canImport(XCTest)</code></dt>
<dd>

``` swift
public func testCaseDidFinish(_ testCase: XCTestCase)
```

</dd>
</dl>

### `testCase(_:didFailWithDescription:inFile:atLine:)`

<dl>
<dt><code>canImport(XCTest)</code></dt>
<dd>

``` swift
public func testCase(_ testCase: XCTestCase, didFailWithDescription description: String, inFile filePath: String?, atLine lineNumber: Int)
```

</dd>
</dl>
