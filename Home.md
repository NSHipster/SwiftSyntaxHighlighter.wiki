# SwiftSyntaxHighlighter

``` swift
open class SwiftSyntaxHighlighter: SyntaxAnyVisitor
```

## Inheritance

`SyntaxAnyVisitor`

## Initializers

### `init(using:)`

``` swift
public init(using scheme: TokenizationScheme.Type)
```

## Properties

### `scheme`

``` swift
let scheme: TokenizationScheme.Type
```

### `tokens`

``` swift
var tokens: [Token]
```

### `html`

``` swift
var html: String
```

## Methods

### `visitAny(_:)`

``` swift
public override func visitAny(_ node: Syntax) -> SyntaxVisitorContinueKind
```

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
