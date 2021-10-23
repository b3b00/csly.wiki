## Parser types ##

Csly uses a [parser combinator](https://en.wikipedia.org/wiki/Parser_combinator) strategy to generate strongly typed parser instances via the `ParserBuilder.BuildParser<T, U>` method. The `BuildParser` method includes two generic arguments; one contains the expression tokens you define and the other is the expected parser output type. More formally, a generated parser object of type ```Parser<IN,OUT>``` will use your expression parser methods and generic `IN` and `OUT` types where:
* ```IN``` is an `enum` type with regex or generic `[Lexeme]` decorators that represent all the tokens (symbols) your language accepts,
* ```OUT``` is the expected output type for the generated parser instance's `Parse(...)` method once it is invoked. 

The `OUT` type can be a value or reference type. More information on expression tokens is available in the [Lexer](lexer) page. In the sample parser discussed in the [Getting started](getting-started) section, the output type is an integer which happens to contain the result of the arithmetic expression passed to the `Parser.Parse(...)` method.

You can examine the generated syntax tree by examining the parser object's `SyntaxTree` property. The tree structure is made up of `SyntaxNode` objects and encodes an [Abstract Syntax Tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) (AST). 

## Typing rules 

The generic types entered at `ParserBuilder` instantiation are checked when `ParserBuilder.BuildParser(...)` is called. These types will be used for syntax tree generation and traversal (see below). If the csly-generated parser instantiation fails no `Exception` will be thrown. Instead, check the `Parser<T, U>.IsError` flag or optionally, whether the `Parser<T, U>.Errors` list is null or not. A non-null list of error messages will be populated with line and column indicators as well as reason for failure where the parse failed. `todo:` link to error message documentation. Additional typing rules are described below.

### `ParserBuilder` and `Parser` generic input and output type convention

The syntax tree generated from your parser implementation defines traversal methods in the parser that csly will use to implement terminal (leaf) and non-terminal (branch) nodes in a syntax tree. Since the expression token type is specified in both `ParserBuilder` and `Parser` `IN` generic parameters, all syntax-tree traversal methods in your custom parser must return a value inheriting from type `IN`. Depending on the nature of the traversal methods defined in your parser, the expected token types must match both the `IN` and `OUT` generic types defined in `ParserBuilder`. See, for example, the traversal methods defined in the [sample implementation](Getting-started#define-the-language-grammar) of `ExpressionParser`. Clause rules can be encoded in both `IN` and `OUT` types.   

Clause rules for both `IN` and `OUT` types can be classified from an object-structured perspective from their patterns:
   * `Token<IN> (rule : MyToken)`: for a terminal clause,
   * `OUT (rule : nonTerminal)`: for a-non terminal clause,
   * `List<Token<IN>>(rule : MyToken+)`: for [multiplied terminal clause](EBNF-parser#repeater-modifiers), 
   * `List<Token<IN>>(rule : nonterminal*)`: for [multiplied non terminal clause](EBNF-parser#repeater-modifiers), 
   * `Group<IN,OUT>(rule : (MyToken nonterminal))`: for a [group/sub rule clause](EBNF-parser#groups--sub-rules), 
   * `ValueOption<OUT> (rule : nonTerminal?)`: for an [optional non terminal clause](EBNF-parser#option-modifier), 
   * `ValueOption<Group<IN,OUT>> (rule : (MyToken nonterminal)?)`: for an [optional group clause](EBNF-parser#groups--sub-rules), 
   * `List<Group<IN,OUT>> (rule : (MyToken noTerminal)*)`: for a [repeated group clause](EBNF-parser#groups--sub-rules). 

Illustrations of each clause rule pattern are as follows:
   * `Token<IN> (X)` can be implemented by returning a simple value type,
   * `OUT (rule : nonTerminal)` means that the clause is followed by another,
   * `List<Token<IN>>(rule : MyToken+)` contains a complete branch of nodes,
   * `List<Token<IN>>(rule : nonterminal*)` contains an incomplete subtree of nodes, 
   * `Group<IN,OUT>(rule : (MyToken nonterminal))` contains a subtree of nodes,
   * `ValueOption<OUT>(rule : nonTerminal?)` specifies that a branch contains an optional closing node,
   * `ValueOption<Group<IN,OUT>>(rule : (MyToken nonterminal)?)` specifies that a subtree may contain optional closing nodes, 
   * `List<Group<IN,OUT>>(rule : (MyToken noTerminal)*)` implements a fully-specified syntax tree. 

An additional way to classify clause rules is as piped or non-piped. Both piped and non-piped rules can also be terminal and non-terminal. Since [alternate, or piped (|) choice rules](EBNF-parser#alternate-choice) are also terminal or non-terminal, the same typing rules apply as for single (non-piped) statements.

More information is provided in the next section, [Implementing a BNF Parser](implementing-a-BNF-parser).

[Getting started](getting-started) ⬅️ Defining your parser ➡️ [Implementing a BNF Parser](implementing-a-BNF-parser)
