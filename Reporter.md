# Reporter

``` swift
public final class Reporter
```

## Initializers

### `init(version:numberOfTests:)`

``` swift
public convenience init(version: Int = TAP.version, numberOfTests: Int)
```

### `init(version:numberOfTests:output:)`

``` swift
public required init<Target: TextOutputStream>(version: Int = TAP.version, numberOfTests: Int, output: inout Target)
```

## Properties

### `output`

``` swift
var output: TextOutputStream
```

## Methods

### `report(_:)`

``` swift
public func report(_ outcome: Outcome)
```

### `report(_:)`

``` swift
public func report(_ bailOut: BailOut)
```
