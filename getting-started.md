## the project

This getting started will guide us through the implementation of really really simple parser : its goal is to parse additions and returns the sum.

For example 
```
"1 + 2 + 3"
will be parsed to 
6
```

## install CSLY 

Install from the NuGet gallery GUI or with the Package Manager Console using the following command:

```Install-Package sly```

or with dotnet core

```dotnet add package sly```

## scan expressions and extract tokens

the first stage of a parser is the scanning step. From a source it extract tokens  or words of the language.
Our language has really few words :
 * numbers : we will stay with integers
 * the + operator
 
 We also need to add a skippable lexeme WS (which match whitespaces) to makes the lexer ignore whitespace). The  whitespaces will not be sent to the parser to avoid clutter the parser with whitespace terminals.

CSLY encodes this token definitions as a mere C# ```enum``` annotated with C# attributes. Each token is annotated with a regular expressions matching it. Here is the full lexer :

```c#

public enum ExpressionToken {

    [Lexeme("[0-9]+")] 
    INT = 1,

    [Lexeme("\\+")] 
    PLUS = 2,

     [Lexeme("[ \\t]+",isSkippable:true)] // the lexeme is marked isSkippable : it will not be sent to the parser and simply discarded.
        WS = 3 

}

```


## Define the language grammar

our grammar is quite easy (BNF notation) : 

```
expression : INT 
expression : term PLUS expression
term : INT

```

CSLY uses BNF notation and attachs visitor methods to each rule. 
Visitor methods have the following properties :
  * return type is the type of the parse result : ```int``` for our language
  * parameters matches each clause of the right hand side of a rule

>#  ⚠️ read carefully the [typing section](typing) to correctly write your visitor methods

here is the visitor for the first rule
```c#
    [Production("expression: INT")]
    public int Primary(Token<ExpressionToken> intToken)
    {
        return intToken.IntValue;
    }
```

whole parser is then 

```c#
public class ExpressionParser
    {
        [Production("expression: INT")]
        public int intExpr(Token<ExpressionToken> intToken)
        {
            return intToken.IntValue;
        }

        [Production("expression : term PLUS expression")]
        public int Expression(int left, Token<ExpressionToken> operatorToken, int right) {
            return left + right;
        }

        [Production("term : INT")]
        public int Expression(Token<ExpressionToken> intToken) {
            return intToken.IntValue;
        }
    }
```

## Build and use the parser

### build using ParserBuilder
```c#
using sly.parser;
using sly.parser.generator;

public class SomeClass {

    public static Parser<ExpressionToken,int> GetParser() {

        var parserInstance = new ExpressionParser();
        var builder = new ParserBuilder<ExpressionToken, int>();
        var Parser = builder.BuildParser(parserInstance, ParserType.LL_RECURSIVE_DESCENT, "expression").Result;

        return Parser;
    }

}
```

### parse an addition

```c#
public class SomeTest {

    public void TestCSLY() {

        string expression = "42  + 42";

        var Parser = SomeClass.GetParser();
        var r = Parser.Parse(expression);

        if (!r.IsError && r.Result != null && r.Result is int)
        {
            Console.WriteLine($"result of <{expression}>  is {(int)r.Result}");
            // outputs : result of <42 + 42>  is 84"
        }
        else
        {
            if (r.Errors !=null && r.Errors.Any())
            {
                // display errors
                r.Errors.ForEach(error => Console.WriteLine(error.ErrorMessage));
            }
        }
    }

}
```

## Going further

CSLY offers much more than this too simple language. Go ahead tothe [wiki](http://github.com/b3b00/csly/wiki) and discover all the features :
  * lexers 
    *  [regex base lexer](RegexLexer) : slow but fully customizable
    *  [generic lexer](GenericLexer) : fast and matches almost every lexing use case
  * parsers :
    * [BNF notation](Parsing-principle-and-BNF-Parser)
    * [EBNF notation](EBNF-parser)  
    * [expression parsing tools](expression-parsing)
    

