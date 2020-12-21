# SwiftSyntaxHighlighter

A syntax highlighter for Swift code.

``` swift
open class SwiftSyntaxHighlighter: SyntaxAnyVisitor
```

## Inheritance

`SyntaxAnyVisitor`

## Initializers

### `init(using:)`

Creates a new syntax highlighter using the specified tokenization scheme.

``` swift
public init(using scheme: TokenizationScheme.Type)
```

> 

> 

#### Parameters

  - scheme: The tokenization scheme.

## Properties

### `tokens`

The highlighted tokens.

``` swift
var tokens: [Token] = []
```

## Methods

### `visitAny(_:)`

Visiting `UnknownSyntax` specifically.

``` swift
public override func visitAny(_ node: Syntax) -> SyntaxVisitorContinueKind
```

#### Parameters

  - node: the node we are visiting.

#### Returns

how should we continue visiting.

### `highlight(source:using:)`

``` swift
public class func highlight(source: String, using scheme: TokenizationScheme.Type) throws -> String
```

### `highlight(file:using:)`

``` swift
public class func highlight(file url: URL, using scheme: TokenizationScheme.Type) throws -> String
```

### `highlight(syntax:using:)`

``` swift
public class func highlight(syntax: SourceFileSyntax, using scheme: TokenizationScheme.Type) throws -> String
```
