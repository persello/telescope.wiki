# RemoteImageError

``` swift
public enum RemoteImageError
```

## Inheritance

`Error`, `LocalizedError`

## Enumeration Cases

### `invalidURL`

``` swift
case invalidURL(stringURL: String)
```

### `notAnImage`

``` swift
case notAnImage(url: URL)
```

### `editNotFound`

``` swift
case editNotFound(tag: String)
```

### `httpError`

``` swift
case httpError(url: URL, code: Int?)
```

### `unknown`

``` swift
case unknown
```

## Properties

### `failureReason`

``` swift
var failureReason: String?
```

### `errorDescription`

``` swift
var errorDescription: String?
```

### `recoverySuggestion`

``` swift
var recoverySuggestion: String?
```
