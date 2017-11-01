# expression parsing

## defining expressions grammar 
Writing an expression grammar is a tedious task. A recursive descent parser is hard to maintain when parsing expressions with multiple precedence levels. So CSLY offers a way to express expression parsing using only operator tokens and precedence level. CSLY will then generates production rules to parse expressions.

An expression operation is noted using the [Operation(token, arity, associativity, precedence)] attribute where

token is the int value of a token
arity is the arity of the expression :
 - 1 for an unary operation
 - 2 for a binary operation
associativity is an Associativity enum member
 - Associativity.Right for right associativity
 -  Associativity.Left for left associativity
precedence is an int stating the precedence level : the higher the int is the higher the precedence is.
Each attribute is associated to a method that will act as the syntax tree visitor for the matching operation.

for example here is a basic example for a numeric expression parser :

``` 
public class SimpleExpressionParser
    {
    
		[Operation((int)ExpressionToken.TIMES, 2, Associativity.Right, 50)]
        [Operation((int)ExpressionToken.DIVIDE, 2, Associativity.Right, 50)]
        public int binaryExpression(int left, Token<ExpressionToken> operation, int right)
        {
            int result = 0;
            switch (operation.TokenID)
            {
                case ExpressionToken.PLUS:
                    {
                        result = left + right;
                        break;
                    }
                case ExpressionToken.MINUS:
                    {
                        result = left - right;
                        break;
                    }
                case ExpressionToken.TIMES:
                    {
                        result = left * right;
                        break;
                    }
                case ExpressionToken.DIVIDE:
                    {
                        result = left / right;
                        break;
                    }
            }
            return result;
        }


        [Operation((int)ExpressionToken.MINUS, 1, Associativity.Right, 100)]
        public  int unaryExpression(Token<ExpressionToken> operation, int value)
        {
            return -value;
        }
``` 
## under the hood
operations generate basic production rules.
LL grammar only manage right associative operator

### about left associativity