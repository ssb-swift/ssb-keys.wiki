# hash(data:​encoding:​)

Base-64 encoded string using a SHA-2 (Secure Hash Algorithm 2) *<SHA-256>* of a given data.

``` swift
public func hash(data:​ String, encoding:​ String.Encoding = .utf8) -> String
```

## Parameters

  - data:​ - data:​ String representation of the data to encode.
  - encoding:​ - encoding:​ String encoding property. Default value is `.utf8`.

## Returns

Base-64 data hash.
