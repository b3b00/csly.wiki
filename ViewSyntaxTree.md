### Viewing syntax tree

CSLY allow to get and visualize the concrete syntax tree after a parse.
The ```ParseResult<IN,OUT>``` class expose the root of the syntax tree as a ```ISyntaxNode<IN>```.

#### Compiling syntax tree to graphviz

```ISyntaxNode<IN>``` can be compiled to a graphviz dot file using  ```GraphVizEBNFSyntaxTreeVisitor<IN>``` (courtesy to [DotNetGraph](https://github.com/vfrz/DotNetGraph) for .dot file generation)

```c#
var result = parser.Result.Parse("2 + 2 * 3");
var tree = result.SyntaxTree;
var graphviz = new GraphVizEBNFSyntaxTreeVisitor<ExpressionToken>();
var root = graphviz.VisitTree(tree);
string graph = graphviz.Graph.Compile(false);
File.Delete("c:\\temp\\tree.dot");
File.AppendAllText("c:\\temp\\tree.dot", graph);
```

the graph for this example is : 


![Syntax tree](https://raw.githubusercontent.com/wiki/b3b00/csly/tree.svg?sanitize=true)