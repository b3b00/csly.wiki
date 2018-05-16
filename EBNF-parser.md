## EBNF notation ##

### repeater modifiers
you can use EBNF notation :
 - '*' to repeat 0 or more the same terminal or non terminal
 - '+' to repeat once or more the same terminal or non terminal
 
 
 
 for repeated elements values passed to ```[Production]``` methods are :
 * ```List<TOut>``` for a repeated non terminal
 * ```List<Token<TIn>>``` for a repeated terminal

 ```
 [Production("listElements: value additionalValue*")]
        public JSon listElements(JSon head, List<JSon> tail)
        {
            JList values = new JList(head);
            values.AddRange(tail);
            return values;
        }
```


  
 See [EBNFJsonParser.cs](https://github.com/b3b00/csly/blob/master/jsonparser/EBNFJSONParser.cs) for a complete EBNF json parser.

 ### option modifier

 the '?' modifier, on a terminal only, allow optional token. The ```Token<TIn>``` parameter has a ```IsEmpty``` property set to ```true``` when the matching token is absent.

 ```
[Production("block: A B? C")]
        public AST listElements(Token<TIn>, a Token<TIn> b, Token<TIn> c)
        {
            if (b.IsEmpty) {
                // do something usefull
            }
            else {
                string bValue = b.Value;
                // do other thing still usefull
            }
        }
```

### ignoring syntax sugar tokens

Sometimes tokens does not bring any semantic value. For example in C like language, brackets ('{') only denotes beginning of blocks but does add any other information. Their only use is to guide the syntax parser. 
So we proposed a way to dismiss this tokens on the visitor methods.
the ```[d]``` (d for discard) modifier marks a token as ignored.
here is an exemple for a C block statement:

```
[Production("block: LBRACKET [d] statement* RBRACKET [d]")]
        public AST listElements( List<AST> statements)
        {
            // any usefull code
        }
```

 
### under the hood, meta consideration on EBNF parsers ###

The EBNF notation has been implemented in CSLY using the BNF notation. The EBNF parser builder is built using the BNF parser builder. Incidently the EBNF parser builder is a good and complete example for BNF parser : [RuleParser.cs](https://github.com/b3b00/csly/blob/master/sly/parser/generator/RuleParser.cs)