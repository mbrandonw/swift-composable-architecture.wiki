# Effect.Subscriber

``` swift
public struct Subscriber
```

## Initializers

### `init(send:complete:)`

``` swift
init(send: @escaping (Output) -> Void, complete: @escaping (Subscribers.Completion<Failure>) -> Void)
```

## Properties

### `_send`

``` swift
let _send: (Output) -> Void
```

### `_complete`

``` swift
let _complete: (Subscribers.Completion<Failure>) -> Void
```

## Methods

### `send(_:)`

``` swift
public func send(_ value: Output)
```

### `send(completion:)`

``` swift
public func send(completion: Subscribers.Completion<Failure>)
```
