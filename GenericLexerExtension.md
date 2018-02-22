### Generic Lexer Extensions ### 
For performance purpose the generic lexer limits the lexems definitions.
Nevertheless an extension mechanism provides a way to add new lexem pattern relying on the FSM backing the generic lexer.
To extend a lexer we need to add transitions and nodes to the underlying FSM.

New generic tokens are denoted with the specifice ```GenericToken.Extension``` value. For instance we can define a date lexem like this

```c#

public enum Extensions {
	[Lexeme(GenericToken.Extension)] 
	DATE,

	[Lexeme(GenericToken.Double)] 
	DOUBLE,
}

``` 

#### building extensions ####

The extensions are build in a callback function called for every token badged with the ```GenericToken.Extension``` value.
The callback signature is a delegate 
```c#
 
public delegate void BuildExtension<IN>( IN token, LexemeAttribute lexem,  GenericLexer<IN> lexer) where IN : struct;

```
where :
* IN is the enum name used for the lexer (```Extensions``` above)
* token is the token to build the extension for
* lexem is the lexem attribute : it allows to get optional parameters for the lexem through ```lexem.GenericTokenParameters``` (```string[]```)
* lexer is the lexer.

##### predefined FSM #####

Here is the predefined FSM that matches all standard tokens (ID, keyword, string , double and sugar)


diagram representing the maximal predifined FSM.
list of named nodes.

##### adding states and transitions #####

API
goto
transition* + precondition
end
callback


#### Building the extended lexer ####

```c#

	BuildExtension<Extensions> extensionBuilder = (Extensions token, LexemeAttribute lexem, GenericLexer<Extensions> lexer) => {
            if (token == Extensions.DATE) {
				// do something interesting here
			}
	}
	
 var lexerRes = LexerBuilder.BuildLexer<Extensions>(new BuildResult<ILexer<Extensions>>(), extensionBuilder);

 ```
 
 
 ### Example ###
 
 new lexem date dd.mm.yyyy
 overlaps double.
 must start after in_double assumin a precondition : value must be "xx.yy"
 then we must find 4 digits
 
 => new diagram
 
 ```c#
 
public static void AddExtension(Extensions token, LexemeAttribute lexem, GenericLexer<Extensions> lexer) {
	if (token == Extensions.DATE) {

		NodeCallback<GenericToken> callback = (FSMMatch<GenericToken> match) => 
		{
			 match.Properties[GenericLexer<Extensions>.DerivedToken] = Extensions.DATE;
			 return match;
		};

		Func<string, bool> checkDate = (string value) => {
			Regex
		}

		var fsmBuilder = lexer.FSMBuilder;

		// TODO
		fsmBuilder.GoTo(GenericLexer<Extensions>.in_double)
			.Transition('.',CheckDate)
			.Mark("start_date")
			.RangeTransition('0','9') // first year digit
			.Mark("y1")
			.RangeTransition('0','9') // second year digit
			.Mark("y2")
			.RangeTransition('0','9') // third year digit
			.Mark("y3")
			.RangeTransition('0','9') // fourth year digit
			.Mark("y4")
			.End(GenericToken.Extension)
			.CallBack(callback);
	}
}
 
 ```
