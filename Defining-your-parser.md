## Parser types ##

Csly uses a [parser combinator](https://en.wikipedia.org/wiki/Parser_combinator) strategy to generate strongly typed parser instances via the `ParserBuilder.BuildParser<T, U>` method. The `BuildParser` method includes two generic arguments; one contains the expression tokens you define and the other is the expected parser output type. More formally, a user-defined parser is  of type ```Parser<IN,OUT>``` where:
* ```IN``` is an `enum` type with regex or generic `[Lexeme]` decorators that represent all the tokens (symbols) your language accepts,
* ```OUT``` is the expected output type for your parser instance's `Parse(...)` method once it is invoked. 

The output generic type can be a value or reference type. ~~Traditionally, it will be a structure encoding an [Abstract Syntax Tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) (AST)~~. In the sample parser discussed in the [Getting started](getting-started) section, the output type is an integer which happens to contain the result of the arithmetic expression passed to the `Parser.Parse(...)` method.

More information on expression tokens is available in the [Lexer](lexer) page.

## Typing rules 

The visiting generic types entered at `ParserBuilder` instantiation are checked when `ParserBuilder.BuildParser(...)` is called.  If the build fails no `Exception` will be thrown. Instead, check the `Parser<T, U>.IsError` flag or optionally, whether the `Parser<T, U>.Errors` list is null or not. A non-null list of error messages will be populated with line and column indicators as well as reason for failure where the parse failed. `todo:` link to documented errors. Additional typing rules are described below.

### `ParserBuilder` and `Parser` generic input and output type convention

Since the expression token type is specified in both `ParserBuilder` and `Parser` ```OUT``` generic parameters, all syntax-tree traversal methods in your custom parser must return a value inheriting from type ```OUT```. Depending on the nature of the traversal methods defined in your parser, the expected token types must match the ```IN``` generic types defined in `ParserBuilder`. See, for example, the traversal methods defined in the (sample implementation)[Getting-started#define-the-language-grammar] of `ExpressionParser`.

Before discussing clause rules, it bears noting that syntax trees (the `Parser` output type) has terminal (leaf) and non-terminal (branch) nodes. These nodes represent the "wording" of rules encoded in the syntax tree. Clause rules can be encoded in both `IN` and `OUT` types and are described here because these rules impact tree-traversal methods that you define in your syntax tree.   

Clause rules for both `IN` and `OUT` types can be classified from an object-structured perspective from their patterns:
   * Token<IN>: for a terminal clause (```rule: MyToken```),
   * OUT: for a non terminal clause (```rule: nonTerminal```),
   * List<Token<IN>>: for [multiplied terminal clause](EBNF-parser#repeater-modifiers) ( ```rule: MyToken+``` )
   * List<Token<IN>>: for [multiplied non terminal clause](EBNF-parser#repeater-modifiers) (``` rule: nonterminal* ```)
   * Group<IN,OUT>: for a [group/sub rule clause](EBNF-parser#groups--sub-rules) (``` rule: (MyToken nonterminal)```)
   * ValueOption<OUT>: for an [optional non terminal clause](EBNF-parser#option-modifier) (``` rule: nonTerminal? ```)
   * ValueOption<Group<IN,OUT>>: for an [optional group clause](EBNF-parser#groups--sub-rules) (``` rule: (MyToken nonterminal)? ```)
   * List<Group<IN,OUT>>: for a [repeated group clause](EBNF-parser#groups--sub-rules) ( ``` rule: (MyToken noTerminal)* ```)

Examples for each clause rule pattern are as follows:
   * `Token<IN>` represents a simple value type output,
   * `OUT` meaning that the clause is followed by another.

An additional way to classify clause rules is as piped or non-piped. Both piped and non-piped rules can also be terminal and non-terminal. Since [alternate, or piped (|) choice rules](EBNF-parser#alternate-choice) are also terminal or non-terminal, the same typing rules apply as for single (non-piped) statements.

More information is provided in the next section, [Implementing a BNF Parser](implementing-a-BNF-parser).

[Getting started](getting-started) ⬅️ Defining your parser ➡️ [Implementing a BNF Parser](implementing-a-BNF-parser)
