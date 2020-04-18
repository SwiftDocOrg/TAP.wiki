# Report

A summary of test results in TAP format.

``` swift
public struct Report
```

## Inheritance

`CustomStringConvertible`

## Initializers

### `init(results:)`

Creates a new report with the specified test results.

``` swift
public init(results: [Result<Outcome, BailOut>])
```

#### Parameters

  - results: The test results.

## Properties

### `version`

The TAP version number.

``` swift
let version: Int
```

From the [TAP v13 specification](https://testanything.org/tap-version-13-specification.html):

> ### The version
> 
> To indicate that this is TAP13 the first line must be
> 
> `TAP version 13`

### `results`

The test results.

``` swift
let results: [Result<Outcome, BailOut>]
```

### `description`

``` swift
var description: String
```

## Methods

### `consolidation(of:)`

Creates a new report that consolidates the test results of other reports.

``` swift
public static func consolidation(of reports: [Report]) -> Report
```

#### Parameters

  - reports: The reports whose test results are consolidated.

#### Returns

A consolidated report of test results.
