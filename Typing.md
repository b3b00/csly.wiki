## parser types ##

CSLY produces strongly typed parsers (and in this sense is close to parser combinators).

A parser is  of type ```Parser<IN,OUT>``` where :
* ```IN``` is the enum token type as seen in [lexer page](https://github.com/b3b00/csly/wiki/Lexer)
* ```OUT``` is the type of object produced bye the parser. Classicaly it will be an Asbtract Syntax Tree (AST) or it may be an int for an expression parser.



## typing rules 

Visitors types are cheked at parser building and errors will be reported making fail the build.
typing rules are described below.

### return and parameters type

As a parser is defined as returning ```OUT``` , all visitor methods must return a value inheriting from type ```OUT```.
Conservely, each visitor parameter must be typed according to ```IN``` and ```OUT``` types:
   * Token<IN> : for a terminal clause (```rule : MyToken```)
   * OUT : for a non terminal clause (```rule : nonTerminal```)
   * List<Token<IN>> : for [multiplied terminal clause](EBNF-parser#repeater-modifiers) ( ```rule : MyToken+``` )
   * List<Token<IN>> : for [multiplied non terminal clause](EBNF-parser#repeater-modifiers) (``` rule : nonterminal* ```)
   * Group<IN,OUT> : for a [group / sub rule clause](EBNF-parser#groups--sub-rules) (``` rule : (MyToken nonterminal)```)
   * ValueOption<OUT> : for an [optional non terminal clause](EBNF-parser#option-modifier) (``` rule : nonTerminal? ```)
   * ValueOption<Group<IN,OUT>> : for an [optional group clause](EBNF-parser#groups--sub-rules) (``` rule : (MyToken nonterminal)? ```)
   * List<Group<IN,OUT>> : for a [repeated group clause](EBNF-parser#groups--sub-rules) ( ``` rule : (MyToken noTerminal)* ```)

As [alternate choice](EBNF-parser#alternate-choice) are either non terminal or terminal the same typing rules as for terminal and non terminal apply

[Getting started](getting-started) ⬅️ Parser typing ➡️ [Parsing principles and BNF parser](parsing-principle-and-BNF-Parser)
