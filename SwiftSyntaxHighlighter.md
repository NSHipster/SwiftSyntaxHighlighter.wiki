# SwiftSyntaxHighlighter

``` swift
open class SwiftSyntaxHighlighter: SyntaxAnyVisitor
```

## Inheritance

`SyntaxAnyVisitor`

## Initializers

## init(using:)

``` swift
public init(using scheme: TokenizationScheme.Type)
```

## Properties

## html

``` swift
var html: String
```

## tokens

``` swift
var tokens: [Token] = []
```

## Methods

## highlight(file:using:)

``` swift
public class func highlight(file url: URL, using scheme: TokenizationScheme.Type) throws -> String
```

## highlight(source:using:)

``` swift
public class func highlight(source: String, using scheme: TokenizationScheme.Type) throws -> String
```

## visitAny(\_:)

``` swift
public override func visitAny(_ node: Syntax) -> SyntaxVisitorContinueKind
```

## highlight(syntax:using:)

``` swift
public class func highlight(syntax: SourceFileSyntax, using scheme: TokenizationScheme.Type) throws -> String
```
