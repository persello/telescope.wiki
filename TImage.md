# TImage

A remote image in the form of a SwiftUI `View`.

``` swift
@available(iOS 14.0, macOS 11, tvOS 14.0, *)
public struct TImage: View, Equatable 
```

## Inheritance

`Equatable`, `View`

## Initializers

### `init(_:)`

Creates a new instance of a Telescope `TImage`.

``` swift
public init(_ remoteImage: RemoteImage?) 
```

#### Parameters

  - remoteImage: The remote image reference.

## Properties

### `body`

The content and behavior of the view.

``` swift
public var body: some View 
```

## Methods

### `scaledToFit()`

Makes the `TImage` fit into its parent. Default behaviour is fill.

``` swift
public func scaledToFit() -> TImage 
```

#### Returns

A new fitted `TImage`.

### `hideProgressView()`

Hides the progress view while loading.

``` swift
public func hideProgressView() -> TImage 
```

> 

#### Returns

A `TImage` without `ProgressView`

### `resizable()`

Makes the current image resizable.

``` swift
public func resizable() -> TImage 
```

#### Returns

A resizable `TImage`.

### `placeholder(_:)`

Adds an error placeholder view.

``` swift
public func placeholder<Placeholder: View>(@ViewBuilder _ placeholder: @escaping () -> Placeholder) -> TImage 
```

#### Parameters

  - placeholder: The placeholder view.

#### Returns

A `TImage` with the specified placeholder.

## Operators

### `==`

``` swift
public static func == (lhs: TImage, rhs: TImage) -> Bool 
```
