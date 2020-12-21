# TokenizationScheme

A type that provides tokens for a highlighter syntax.

``` swift
public protocol TokenizationScheme
```

## Requirements

### tokens(for:​)

Returns the highlighted tokens for a SwiftSyntax node.

``` swift
static func tokens(for syntax: Syntax) -> [Token]
```

#### Parameters

  - syntax: The syntax node to be highlighted.

#### Returns

An array of highlighted tokens.
