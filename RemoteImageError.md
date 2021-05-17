# RemoteImageError

An enum containing all the package-related errors not coming from already-existing ones.

``` swift
public enum RemoteImageError: Error 
```

## Inheritance

`Error`, `LocalizedError`

## Enumeration Cases

### `invalidURL`

An error thrown when an invalid URL string is passed to an initializer.

``` swift
case invalidURL(stringURL: String)
```

### `notAnImage`

An error thrown when the file referenced by the URL is not a valid image.

``` swift
case notAnImage(url: URL)
```

### `editNotFound`

An error thrown when the specified edited file couldn't be found in the cache.

``` swift
case editNotFound(tag: String)
```

### `httpError`

A generic http error (non-200).

``` swift
case httpError(url: URL, code: Int?)
```

### `unknown`

An unknown error that should never happen when getting an image.

``` swift
case unknown
```

## Properties

### `failureReason`

A localized message describing the reason for the failure.

``` swift
public var failureReason: String? 
```

### `errorDescription`

A localized message describing what error occurred.

``` swift
public var errorDescription: String? 
```

### `recoverySuggestion`

A localized message describing how one might recover from the failure.

``` swift
public var recoverySuggestion: String? 
```
