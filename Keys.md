# Keys

``` swift
public struct Keys
```

## Inheritance

`Decodable`, `Encodable`

## Initializers

### `init(from:)`

Conforms to Codable *\<[Decodable](https://developer.apple.com/documentation/swift/decodable)\>* protocol creating
a new Keys instance from an external representation like a JSON string.

``` swift
public init(from decoder: Decoder) throws
```

#### Parameters

  - decoder: - decoder: The decoder to read data from.

#### Throws

Throws an error if reading from the decoder fails, or if the data read is corrupted or otherwise invalid.

## Methods

### `encode(to:)`

Conforms to Codable *\<[Encodable](https://developer.apple.com/documentation/swift/encodable)\>* protocol to
transform the Keys values to strings appending the encryption type and adds a new value named `id` prefixed with
the `@` symbol. If the value fails to encode anything, encoder will encode an empty keyed container in its
place.

``` swift
public func encode(to encoder: Encoder) throws
```

#### Parameters

  - encoder: - encoder: The encoder to write data to.

#### Throws

Throws an error if any values are invalid for the given encoder’s format.

### `toJSON()`

Transform Keys to a JSON representation including an additional property named `id` which is the public key
prefixed by the symbol `@`.

``` swift
public func toJSON() -> String
```

#### Returns

Keys as a JSON string.
