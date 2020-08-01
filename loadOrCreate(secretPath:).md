# loadOrCreate(secretPath:​)

Loads the user's SSB credentials as `<Keys>`, contained in a given file path. If the file does not exist, it will
create a new set of SSB credentials `<Keys>` and will store them in a file located in the given path.

``` swift
public func loadOrCreate(secretPath:​ String?) throws -> Keys
```

## Parameters

  - secretPath:​ - secretPath:​ Path to the *secret* file containing the user's SSB credentials `<Keys>`. If a path is not provided this defaults to `~/.ssb/secret`.

## Throws

Throws an error if the *secret* file does not contains valid SSB credentials `<Keys>`.

## Returns

The user's SSB credentials as `<Keys>`.
