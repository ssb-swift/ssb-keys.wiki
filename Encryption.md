# Encryption

Encryption types supported by SSBKeys. Currently, SSB supports Ed25519 only, so Swift SSB will keep it that way
unless there is interest in the community to support additional encryption types across the different
implementations of SSB.

``` swift
public enum Encryption: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `ed25519`

EdDSA signature scheme using SHA-512 (SHA-2) and Curve25519.

``` swift
case ed25519
```
