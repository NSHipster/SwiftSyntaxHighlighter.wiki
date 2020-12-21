# Pygments

A tokenization scheme compatible with the
[Pygments](https:​//pygments.org) syntax highlighter.

``` swift
public enum Pygments
```

## Inheritance

[`TokenizationScheme`](./TokenizationScheme)

## Methods

### `tokens(for:)`

Returns the highlighted tokens for a SwiftSyntax node.

``` swift
public static func tokens(for syntax: Syntax) -> [Token]
```

#### Parameters

  - syntax: The syntax node to be highlighted.

#### Returns

An array of highlighted tokens.
