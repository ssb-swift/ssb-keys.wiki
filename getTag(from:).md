# getTag(from:​)

Tag from a given value that corresponds to the type of encryption used to create those Keys.

``` swift
public func getTag(from value:​ String) -> String
```

## Parameters

  - value:​ - value:​ Value to get the tag from i.e., an SSB private/public key or id.

## Returns

Tag or encryption type used to encode the value.
