# StorePublisher

A publisher of store state.

``` swift
@dynamicMemberLookup public struct StorePublisher<State>: Publisher
```

## Inheritance

`Publisher`

## Nested Type Aliases

### `Output`

``` swift
public typealias Output = State
```

### `Failure`

``` swift
public typealias Failure = Never
```

## Initializers

### `init(_:)`

``` swift
init<P>(_ upstream: P) where P: Publisher, Failure == P.Failure, Output == P.Output
```

## Properties

### `upstream`

``` swift
let upstream: AnyPublisher<State, Never>
```

## Methods

### `receive(subscriber:)`

``` swift
public func receive<S>(subscriber: S) where S: Subscriber, Failure == S.Failure, Output == S.Input
```
