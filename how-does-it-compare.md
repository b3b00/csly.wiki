# Comparison

There are many parser generator available for C# out there. Here is how CSLY compares to some common librairies.
Remember this comparison is strongly biased. It simply reflects the motivations behind CSLY. 

## [ANTLR](https://github.com/antlr/antlr4/)

ANTLR is the reference for parser generators. It can generate fast parser for languages ranging from simple DSL to full featured language.
Compared to CSLY :

Pros :
 -  powerfulness and capacities : many features (token channels, island grammars) have no equivalent in CSLY
 -  it is fast, maybe the fastest !
 -  Grammar is clearly decoupled and readable

Cons :
 - you need an extra build step which complicates setup
 - It is not strongly typed . at least as strongly as CSLY
 
## [Sprache](https://github.com/sprache/Sprache) and [Eto.Parse](https://github.com/picoe/Eto.Parse)

Pros : 
 - embeddable, you don't need an extra build step

Cons :
 - Despite linq expressions may look similar to (E)BNF syntax, grammar is not as easily readable.
 - Monadic parsers may be difficult to grok
        

## hand crafted parsers
OK that's not a library, but you often find some really simple language parsed with handmade parsers.

Pros :
 - embedded by nature and no dependency
 - real flexible error reporting


Cons :
 - repetitive code
 - left recursion  :
   -  handling right associative expressions may be cumbersome
 - quickly became unsustainable as the grammar grows (really quickly in fact)

