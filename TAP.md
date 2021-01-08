# TAP

A top-level namespace for the Test Anything Protocol (TAP).

``` swift
public enum TAP
```

## Properties

### `version`

The TAP version number.

``` swift
let version: Int = 13
```

From the [TAP v13 specification](https://testanything.org/tap-version-13-specification.html):

> ### The version
> 
> To indicate that this is TAP13 the first line must be
> 
> `TAP version 13`

## Methods

### `run(_:)`

Runs the specified tests and prints the results in TAP format to standard output.

``` swift
public static func run(_ tests: [Test]) throws
```

#### Parameters

  - tests: The tests to run.

#### Throws

If any tests throw an error that isn't `BailOut` or `Directive`.

### `run(_:output:)`

Runs the specified tests and prints the results in TAP format to a specified output.

``` swift
public static func run<Target: TextOutputStream>(_ tests: [Test], output: inout Target) throws
```

  - Parameters
    
      - tests: The tests to run.
      - output: Where to report results.

#### Throws

If any tests throw an error that isn't `BailOut` or `Directive`.
