## Full examples ##

Full examples are available under :
- [jsonparser](https://github.com/b3b00/sly/blob/dev/src/samples/jsonparser) : a json parser, both BNF and EBNF notation. also provides 2 different lexers
- [expressionParser](https://github.com/b3b00/sly/blob/dev/src/samples/expressionParser/ExpressionParser.cs) : a mathematical expression parser
- [While Language](https://github.com/b3b00/csly/tree/dev/src/samples/while) : a dummy language inspired by this [parsec sample](https://wiki.haskell.org/Parsing_a_simple_imperative_language). While-lang compiles to .net IL. It uses EBNF notation and both 
   * [regex lexer](https://github.com/b3b00/csly/blob/dev/src/samples/while/parser/WhileToken.cs)
   * [generic lexer](https://github.com/b3b00/csly/blob/dev/src/samples/while/parser/WhileTokenGeneric.cs)
- [simple expression parser](https://github.com/b3b00/csly/blob/dev/src/samples/SimpleExpressionParser/SimpleExpressionParser.cs) shows the use of an expression parser generator. expression parser generator is also uqed by [while-lang](https://github.com/b3b00/csly/blob/dev/src/samples/while/parser/WhileParser.cs)
- You can also look at Tests that presents a simple EBNF grammar in [EBNFTests](https://github.com/b3b00/sly/blob/master/ParserTests/EBNFTests.cs)