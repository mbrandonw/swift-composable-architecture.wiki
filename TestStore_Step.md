# TestStore.Step

<dl>
<dt><code>DEBUG</code></dt>
<dd>

A single step of a `TestStore` assertion.

``` swift
public struct Step
```

</dd>
</dl>

## Initializers

### `init(_:file:line:)`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
private init(_ type: StepType, file: StaticString = #file, line: UInt = #line)
```

</dd>
</dl>

## Properties

### `type`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
let type: StepType
```

</dd>
</dl>

### `file`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
let file: StaticString
```

</dd>
</dl>

### `line`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
let line: UInt
```

</dd>
</dl>

## Methods

### `send(_:file:line:_:)`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

A step that describes an action sent to a store and asserts against how the store's state
is expected to change.

``` swift
public static func send(_ action: LocalAction, file: StaticString = #file, line: UInt = #line, _ update: @escaping (inout LocalState) -> Void = { _ in }) -> Step
```

#### Parameters

  - action: - action: An action to send to the test store.
  - update: - update: A function that describes how the test store's state is expected to change.

#### Returns

A step that describes an action sent to a store and asserts against how the store's state is expected to change.

</dd>
</dl>

### `receive(_:file:line:_:)`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

A step that describes an action received by an effect and asserts against how the store's
state is expected to change.

``` swift
public static func receive(_ action: Action, file: StaticString = #file, line: UInt = #line, _ update: @escaping (inout LocalState) -> Void = { _ in }) -> Step
```

#### Parameters

  - action: - action: An action the test store should receive by evaluating an effect.
  - update: - update: A function that describes how the test store's state is expected to change.

#### Returns

A step that describes an action received by an effect and asserts against how the store's state is expected to change.

</dd>
</dl>

### `environment(file:line:_:)`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

A step that updates a test store's environment.

``` swift
public static func environment(file: StaticString = #file, line: UInt = #line, _ update: @escaping (inout Environment) -> Void) -> Step
```

#### Parameters

  - update: - update: A function that updates the test store's environment for subsequent steps.

#### Returns

A step that updates a test store's environment.

</dd>
</dl>

### `` `do`(file:line:_:) ``

<dl>
<dt><code>DEBUG</code></dt>
<dd>

A step that captures some work to be done between assertions

``` swift
public static func `do`(file: StaticString = #file, line: UInt = #line, _ work: @escaping () -> Void) -> Step
```

#### Parameters

  - work: - work: A function that is called between steps.

#### Returns

A step that captures some work to be done between assertions.

</dd>
</dl>
