# AlertState.Button

``` swift
public struct Button
```

## Properties

### `action`

``` swift
var action: Action?
```

### `type`

``` swift
var type: `Type`
```

## Methods

### `cancel(_:send:)`

``` swift
public static func cancel(_ label: String, send action: Action? = nil) -> Self
```

### `cancel(send:)`

``` swift
public static func cancel(send action: Action? = nil) -> Self
```

### `` `default`(_:send:) ``

``` swift
public static func `default`(_ label: String, send action: Action? = nil) -> Self
```

### `destructive(_:send:)`

``` swift
public static func destructive(_ label: String, send action: Action? = nil) -> Self
```

### `toSwiftUI(send:)`

``` swift
func toSwiftUI(send: @escaping (Action) -> Void) -> SwiftUI.Alert.Button
```
