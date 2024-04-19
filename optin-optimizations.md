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


## sample benchmarking

here are the results of some benchmarking with both optimizations. It clearly shows that optimizations produce different results depending on grammar.

### json parser 

| Method   | UseMemoization | BroadenTokenWindow | Mean      | Error    | StdDev    | Gen0       | Gen1      | Gen2      | Allocated |
|--------- |-------- |-------- |----------:|---------:|----------:|-----------:|----------:|----------:|----------:|
| **TestJson** | **False**   | **False**   |  **88.18 ms** | **1.689 ms** |  **1.579 ms** |  **9833.3333** | **4000.0000** | **1500.0000** |  **56.26 MB** |
| **TestJson** | **False**   | **True**    |  **87.36 ms** | **1.686 ms** |  **2.524 ms** | **10000.0000** | **3500.0000** | **1333.3333** |  **58.68 MB** |
| **TestJson** | **True**    | **False**   | **152.28 ms** | **5.975 ms** | **17.143 ms** | **12000.0000** | **4750.0000** | **2250.0000** |  **68.88 MB** |
| **TestJson** | **True**    | **True**    | **164.18 ms** | **4.283 ms** | **12.495 ms** | **12333.3333** | **4666.6667** | **2000.0000** |  **71.29 MB** |

## indented while 

| Method        | UseMemoization | BroadenTokenWindow | Mean     | Error    | StdDev   | Gen0    | Allocated |
|-------------- |-------- |-------- |---------:|---------:|---------:|--------:|----------:|
| **TestBackTrack** | **False**   | **False**   | **58.32 μs** | **1.388 μs** | **4.005 μs** | **22.0947** |  **90.73 KB** |
| **TestBackTrack** | **False**   | **True**    | **57.69 μs** | **1.174 μs** | **3.313 μs** | **22.1558** |  **90.63 KB** |
| **TestBackTrack** | **True**    | **False**   | **56.08 μs** | **1.403 μs** | **4.092 μs** | **22.0947** |  **90.73 KB** |
| **TestBackTrack** | **True**    | **True**    | **70.44 μs** | **3.085 μs** | **8.951 μs** | **22.1558** |  **90.63 KB** |

## parser from [#414](https://github.com/b3b00/csly/issues/414)

| Method        | UseMemoization | BroadenTokenWindow | Mean      | Error     | StdDev    | Median    | Gen0        | Gen1       | Gen2      | Allocated |
|-------------- |-------- |-------- |----------:|----------:|----------:|----------:|------------:|-----------:|----------:|----------:|
| **TestBackTrack** | **False**   | **False**   | **927.96 ms** | **33.831 ms** | **94.307 ms** | **898.35 ms** | **183000.0000** | **39000.0000** | **7000.0000** | **978.48 MB** |
| **TestBackTrack** | **False**   | **True**    | **890.39 ms** | **27.614 ms** | **79.673 ms** | **878.01 ms** | **180000.0000** | **39000.0000** | **8000.0000** | **971.88 MB** |
| **TestBackTrack** | **True**    | **False**   |  **32.14 ms** |  **1.680 ms** |  **4.849 ms** |  **31.75 ms** |   **2000.0000** |  **2000.0000** | **1666.6667** |  **23.81 MB** |
| **TestBackTrack** | **True**    | **True**    |  **32.33 ms** |  **1.964 ms** |  **5.698 ms** |  **31.63 ms** |   **1785.7143** |  **1714.2857** | **1428.5714** |   **23.8 MB** |