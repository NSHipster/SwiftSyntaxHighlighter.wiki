# Token

A highlighter token.

``` swift
public struct Token: Equatable, Hashable, Codable
```

## Inheritance

`Codable`, `Equatable`, `Hashable`

## Initializers

### `init(_:kind:)`

Create a new highlighter token with the specified text and kind.

``` swift
public init<Kind: TokenKind>(_ text: String, kind: Kind.Type)
```

#### Parameters

  - text: The token text.
  - kind: The kind of token.

## Properties

### `text`

The token text.

``` swift
var text: String
```

### `className`

The name of the token kind.

``` swift
var className: String?
```

### `html`

An HTML representation of the highlighter token.

``` swift
var html: String
```
