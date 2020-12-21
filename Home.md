# Types

  - [Token](./Token):
    A highlighter token.
  - [SwiftSyntaxHighlighter](./SwiftSyntaxHighlighter):
    A syntax highlighter for Swift code.
  - [Pygments](./Pygments):
    A tokenization scheme compatible with the
    [Pygments](https://pygments.org) syntax highlighter.
  - [Comment](./Comment):
    Comments
  - [Comment.SingleLine](./Comment_SingleLine):
    Comments that end at the end of the line
  - [Comment.MultiLine](./Comment_MultiLine):
    Mutliline comments
  - [Comment.Preprocessor](./Comment_Preprocessor):
    Preprocessor comments such as \<% %\> in ERb
  - [Comment.SpecialData](./Comment_SpecialData):
    Special data in comments such as @license in Javadoc
  - [Error](./Error):
    Lexer errors
  - [Keyword](./Keyword):
    Any keyword
  - [Keyword.Constant](./Keyword_Constant):
    Keywords that are constants
  - [Keyword.Declaration](./Keyword_Declaration):
    Keywords used for variable declaration (e.g. var in javascript)
  - [Keyword.Namespace](./Keyword_Namespace):
    Keywords used for namespace declarations
  - [Keyword.Pseudo](./Keyword_Pseudo):
    Keywords that aren't really keywords
  - [Keyword.Reserved](./Keyword_Reserved):
    Keywords which are reserved (such as end in Ruby)
  - [Keyword.TypeIdentifier](./Keyword_TypeIdentifier):
    Keywords which refer to a type id (such as int in C)
  - [Literal](./Literal):
    Any literal (if not further defined)
  - [Literal.Date](./Literal_Date):
    Date literals
  - [Literal.String](./Literal_String):
    String literals
  - [Literal.String.BacktickQuoted](./Literal_String_BacktickQuoted):
    String enclosed in backticks
  - [Literal.String.Character](./Literal_String_Character):
    Token type for single characters
  - [Literal.String.Documentation](./Literal_String_Documentation):
    Documentation strings (such as in Python)
  - [Literal.String.SingleQuoted](./Literal_String_SingleQuoted):
    Single quoted strings
  - [Literal.String.DoubleQuoted](./Literal_String_DoubleQuoted):
    Double quoted strings
  - [Literal.String.EscapedSequence](./Literal_String_EscapedSequence):
    Escaped Sequence in String Literal
  - [Literal.String.Heredoc](./Literal_String_Heredoc):
    For "heredoc" strings (e.g. in Ruby)
  - [Literal.String.Interpolated](./Literal_String_Interpolated):
    For interpoled part in strings (e.g. in Ruby)
  - [Literal.String.RegularExpression](./Literal_String_RegularExpression):
    Regular expressions literals
  - [Literal.String.Symbol](./Literal_String_Symbol):
    Symbols (such as :foo in Ruby)
  - [Literal.String.Other](./Literal_String_Other):
    Token type for any other strings (for example %q{foo} string constructs in Ruby)
  - [Literal.Number](./Literal_Number):
    Any number literal (if not further defined)
  - [Literal.Number.Integer](./Literal_Number_Integer):
    Integer literals
  - [Literal.Number.Integer.Long](./Literal_Number_Integer_Long):
    Long interger literals
  - [Literal.Number.FloatingPoint](./Literal_Number_FloatingPoint):
    Float numbers
  - [Literal.Number.Binary](./Literal_Number_Binary):
    Binary literals
  - [Literal.Number.Octal](./Literal_Number_Octal):
    Octal literals
  - [Literal.Number.Hexadecimal](./Literal_Number_Hexadecimal):
    Hex numbers
  - [Name](./Name):
    Variable/function names
  - [Name.Attribute](./Name_Attribute):
    Attributes (in HTML for instance)
  - [Name.Builtin](./Name_Builtin):
    Builtin names which are available in the global namespace
  - [Name.PseudoBuiltin](./Name_PseudoBuiltin):
    Builtin names that are implicit (such as self in Ruby)
  - [Name.Class](./Name_Class):
    For class declaration
  - [Name.Constant](./Name_Constant):
    For constants
  - [Name.Decorator](./Name_Decorator):
    For decorators in languages such as Python or Java
  - [Name.Entity](./Name_Entity):
    Token for entitites such as   in HTML
  - [Name.Exception](./Name_Exception):
    Exceptions and errors (e.g. ArgumentError in Ruby)
  - [Name.Function](./Name_Function):
    Function names
  - [Name.Property](./Name_Property):
    Token for properties
  - [Name.Label](./Name_Label):
    For label names
  - [Name.Namespace](./Name_Namespace):
    Token for namespaces
  - [Name.Other](./Name_Other):
    For other names
  - [Name.Tag](./Name_Tag):
    Tag mainly for markup such as XML or HTML
  - [Name.Variable](./Name_Variable):
    Token for variables
  - [Name.Variable.Class](./Name_Variable_Class):
    Token for class variables (e.g. @@var in Ruby)
  - [Name.Variable.Global](./Name_Variable_Global):
    For global variables (such as $LOAD\_PATH in Ruby)
  - [Name.Variable.Instance](./Name_Variable_Instance):
    Token for instance variables (such as @var in Ruby)
  - [Operator](./Operator):
    Operators (commonly +, -, /, \*)
  - [Operator.Word](./Operator_Word):
    Word operators (e.g. and)
  - [Other](./Other):
    Token for data not matched by a parser (e.g. HTML markup in PHP code)
  - [Punctuation](./Punctuation):
    Word operators (e.g. and)
  - [Text](./Text):
    Unhighlighted text
  - [Text.Whitespace](./Text_Whitespace):
    Specially highlighted whitespace
  - [Text](./Text):
    Unhighlighted text.
  - [Comment](./Comment):
    A code comment.
  - [Documentation](./Documentation):
    A documentation comment.
  - [StringLiteral](./StringLiteral):
    A string literal.
  - [CharacterLiteral](./CharacterLiteral):
    A character literal.
  - [NumberLiteral](./NumberLiteral):
    A number literal.
  - [Keyword](./Keyword):
    A language keyword.
  - [Directive](./Directive):
    A directive.
  - [Attribute](./Attribute):
    An attribute.
  - [TypeDeclaration](./TypeDeclaration):
    A type declaration.
  - [OtherDeclaration](./OtherDeclaration):
    A non-type declaration.
  - [ClassName](./ClassName):
    The name of a class in an expression.
  - [FunctionName](./FunctionName):
    The name of a function in an expression.
  - [Constant](./Constant):
    The name of a constant in an expression.
  - [TypeName](./TypeName):
    The name of a type in an expression.
  - [Variable](./Variable):
    The name of a variable in an expression.
  - [Placeholder](./Placeholder):
    A code placeholder.
  - [Xcode](./Xcode)

# Protocols

  - [TokenKind](./TokenKind):
    A type that represents a kind of token within a tokenization scheme.
  - [TokenizationScheme](./TokenizationScheme):
    A type that provides tokens for a highlighter syntax.
  - [PygmentsTokenKind](./PygmentsTokenKind)
  - [XcodeTokenKind](./XcodeTokenKind)
