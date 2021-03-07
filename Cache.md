# Cache

``` swift
public protocol Cache
```

## Requirements

### get(\_:​)

Get the `UIImage` of this `URL` from the fastest source.

``` swift
func get(_ imageURL: URL) throws -> UIImage
```

#### Parameters

  - Parameter: The `URL` object to lookup.

### get(\_:​with:​)

Get the edited version of this `URL` identified by the specified tag.

``` swift
func get(_ imageURL: URL, with tag: String) throws -> UIImage
```

#### Parameters

  - : The `URL` object to consider.
  - tag: The edit tag for looking up the requested image.

### delete(\_:​tag:​)

``` swift
func delete(_ imageURL: URL, tag: String?) throws
```

### deleteAll()

``` swift
func deleteAll() throws
```

### refresh(\_:​)

``` swift
func refresh(_ imageURL: URL) throws
```

### refreshAll()

``` swift
func refreshAll() throws
```

### edit(\_:​new:​saveWith:​)

``` swift
func edit(_ imageURL: URL, new image: UIImage, saveWith tag: String) throws
```

### refreshTime

``` swift
var refreshTime: TimeInterval
```

### fileCacheFolder

``` swift
var fileCacheFolder: URL
```

### fileFormatPolicy

``` swift
var fileFormatPolicy: FileFormatPolicy
```
