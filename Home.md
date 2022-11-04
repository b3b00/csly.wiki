Welcome to the csly wiki! Csly is a parser generator implementing some features of 
parser combinators-generators like lex and yacc, 
also known from their GNU implementations, [Flex and Bison](https://www.gnu.org/software/bison/).

## Why?
I needed a solution for building  parsers and found all existing solutions either 
 - too complicated to integrate with an additional build step, such as [ANTLR](http://www.antlr.org/),
 - too different from the classical Backus–Naur form (BNF) notation used in parser combinators like [sprache](https://github.com/sprache/Sprache) or [Eto.Parse](https://github.com/picoe/Eto.Parse). 
 
These tools are great, but I don't feel comfortable with them. More on this at [How does csly compare to other options](https://github.com/b3b00/csly/wiki/How-does-csly-compare).

## General principle

Csly is highly inspired by the Python lex yacc library ([PLY](http://www.dabeaz.com/ply/)). The parser and lexer implementations can be invoked from just two C# types:
 - a C# ```enum```  that describes every token,
 - a C# ```class``` containing every grammar rule and its associated action to transform the syntaxic tree.  
 
## How to use csly

Csly is a composite library containing: 
* a [lexer](https://github.com/b3b00/csly/wiki/Lexer) component which makes it easy to write a lexer/scanner,
* a parser component which can be used to write parsers with 
[BNF](https://github.com/b3b00/csly/wiki/BNF-Parser) or [EBNF notation](https://github.com/b3b00/csly/wiki/EBNF-Parser),
 * an [expression parsing](https://github.com/b3b00/csly/wiki/expression-parsing) component.

## Installation

Install from the NuGet gallery GUI or with the Package Manager Console using the following command:

```Install-Package sly```

or with dotnet core 

```dotnet add package sly```

## CSLY CLI companion tool

The [CSLY CLI companion tool](https://github.com/b3b00/cslycli) allow to quickly test and debug formal grammar for CSLY.
Its documentation is still a work in progress. 


---

Home ➡️ [Getting started](Getting-started)