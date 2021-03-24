Welcome to the csly wiki!

this wiki presents the main functionnality of CSLY.

 #LY is a parser generator halfway between parser combinators and parser generator like 


## Why?

I needed a solution for building  parsers and found all existing solution either 
 - too complicated to integrate with an additional build step as with [ANTLR](http://www.antlr.org/)   
 - or too different from the classical BNF notation as parser combinators like [sprache](https://github.com/sprache/Sprache) or [Eto.Parse](https://github.com/picoe/Eto.Parse). These tools are great, but I don't feel comfortable with them.

More on this here : [How does it compare](https://github.com/b3b00/csly/wiki/how-does-it-compare)

## General principle

SLY is highly inspired by the python lex yacc library ([PLY](http://www.dabeaz.com/ply/))

The parser and lexer implementations fully reside in a only 2 C# artifacts :
 - a C# ```enum```  that describes every token ;
 - a C# ```class``` containing every grammar rule and its associated action to transform the syntaxic tree.  
 
## How to use

#LY is a composite library : 
* a [lexer](https://github.com/b3b00/csly/wiki/Lexer) component allows to easily write a lexer/ scanner
* a parser component allows to write parsers with
   - [BNF notation](https://github.com/b3b00/csly/wiki/BNF-Parser)
   - [EBNF notation](https://github.com/b3b00/csly/wiki/EBNF-Parser)
 * finallly an [expression parsing](https://github.com/b3b00/csly/wiki/expression-parsing) component simplifies the parse of expressions.

## Installation

Install from the NuGet gallery GUI or with the Package Manager Console using the following command:

```Install-Package sly```

or with dotnet core 

```dotnet add package sly```

