# DebugEnvironment

An environment for debug-printing reducers.

``` swift
public struct DebugEnvironment
```

## Initializers

### `init(printer:queue:)`

``` swift
public init(printer: @escaping (String) -> Void = { print($0) }, queue: DispatchQueue)
```

### `init(printer:)`

``` swift
public init(printer: @escaping (String) -> Void = { print($0) })
```

## Properties

### `printer`

``` swift
var printer: (String) -> Void
```

### `queue`

``` swift
var queue: DispatchQueue
```
