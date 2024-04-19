# Opt-In optimizations (from v3.1.0)

CSLY comes with some optimizations that can be enabled for parsers.
Theses optimizations are not always relevant according to your parser structure. An optimization may produce interesting results for an expression grammar and causes performance losses for a JSON parser (JSON is relatively easy to parse and does not need any special optimization to be fast enough)

Optimizations are enabled with the help of C# attributes on the parser class.
Many optimizations can be used simultaneously.

For now 2 optimizations are available.

## Use Memoization

The idea of this optimization is to cache intermediary parsing result to limit backtracking, at the cost of memory use. 
When a grammar does not need too much bactracking this optimization might be a bad fit.

The C# attribute is `UseMemoization`

```C#
[UseMemoization]
public class MyParser {
    // parser definition
}
```

## Broaden token window

Natively CSLY only use one token to choose production rules. With this optimization it can look ahead 2 tokens in some cases which might limit backtracking.
Once again this optimization must be tested as it may not be a good choice

This optimization may be dwarfed by the [Use Memoization](#Use-Memoization) optimization.

The C# attribute is `BroadenTokenWindow`

```C#
[BroadenTokenWindow]
public class MyParser {
    // parser definition
}
```
