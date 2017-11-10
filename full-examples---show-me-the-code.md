## Full examples ##

Full examples are available under :
- [jsonparser](https://github.com/b3b00/sly/blob/dev/samples/jsonparser/JSONParser.cs) : a json parser, both BNF and ZBNF notation. also provides 2 different lexers
- [expressionParser](https://github.com/b3b00/sly/blob/dev/samples/expressionParser/ExpressionParser.cs) : a mathematical expression parser
- [While Language](https://github.com/b3b00/csly/tree/dev/samples/while) : a dummy language inspired by this [parsec sample](https://wiki.haskell.org/Parsing_a_simple_imperative_language). While-lang compiles to .net IL. uses EBNF notation and both 
   * [regex lexer](https://github.com/b3b00/csly/blob/dev/samples/while/parser/WhileToken.cs)
   * [generic lexer](https://github.com/b3b00/csly/blob/dev/samples/while/parser/WhileTokenGeneric.cs)
- [simple expression parser](https://github.com/b3b00/csly/blob/dev/samples/SimpleExpressionParser/SimpleExpressionParser.cs) shows the use of an expeession parser generator. expression partser generator is alqo uqed by while lang.
- You can also look at Tests that presents a simple EBNF grammar in [EBNFTests](https://github.com/b3b00/sly/blob/master/ParserTests/EBNFTests.cs)