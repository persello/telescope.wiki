# RemoteImage

Represents an image that is loaded from a remote resource path.

``` swift
public class RemoteImage 
```

## Inheritance

`Equatable`

## Initializers

### `init(imageURL:)`

Initializes a new remote image from an `URL`.

``` swift
public init(imageURL url: URL) 
```

#### Parameters

  - url: The image URL.

### `init?(stringURL:)`

Initializes a new remote image with a `String` representation of the URL.

``` swift
public convenience init?(stringURL: String) throws 
```

#### Parameters

  - stringURL: The image URL in a `String` form.

#### Throws

`RemoteImageError.invalidURL` if the URL can't be parsed.

## Properties

### `cache`

The local caching system for this instance of `RemoteImage`.

``` swift
public var cache: Cache = TelescopeImageCache.shared
```

## Methods

### `preload()`

Preloads the image right now.

``` swift
public func preload() throws -> RemoteImage 
```

> 

#### Throws

Errors coming from the caching system. Depends on the system chosen.

#### Returns

This `RemoteImage` instance, but preloaded.

### `image(withSize:completion:)`

Returns the enclosed image, getting it from the nearest source.

``` swift
public func image(withSize: CGSize? = nil, completion: @escaping (UIImage?) -> Void) throws 
```

> 

> 

#### Parameters

  - completion: Completion handler.
  - withSize: The desired size of the image after scaling. The image will be cached with this size. If `nil`, no scaling will happen.

#### Throws

Errors coming from the caching system. Depends on the system chosen.

### `editOriginal(newImage:)`

Edits the original image

``` swift
public func editOriginal(newImage: UIImage) throws 
```

#### Parameters

  - newImage: The edited image.

#### Throws

Errors coming from the caching system. Depends on the system chosen.

## Operators

### `==`

``` swift
public static func == (lhs: RemoteImage, rhs: RemoteImage) -> Bool 
```
