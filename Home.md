# Types

  - [Encryption](./Encryption):​
    Encryption types supported by SSBKeys. Currently, SSB supports Ed25519 only, so Swift SSB will keep it that way
    unless there is interest in the community to support additional encryption types across the different
    implementations of SSB.
  - [Keys](./Keys):​
    Keys is a struct that follows the SSB's keys object form, but using Swift native types instead of a serialized JSON
    for easy manipulation during development.

# Global Functions

  - [loadOrCreate(secretPath:​)](./loadOrCreate\(secretPath:​\)):​
    Loads the user's SSB credentials as `<Keys>`, contained in a given file path. If the file does not exist, it will
    create a new set of SSB credentials `<Keys>` and will store them in a file located in the given path.
  - [getTag(from:​)](./getTag\(from:​\)):​
    Tag from a given value that corresponds to the type of encryption used to create those Keys.
  - [hash(data:​encoding:​)](./hash\(data:​encoding:​\)):​
    Base-64 encoded string using a SHA-2 (Secure Hash Algorithm 2) *<SHA-256>* of a given data.
