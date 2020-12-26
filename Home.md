Welcome to the GraphOffline developer wiki!

There some developer information about classes/architecture.

Base data class is [IGraph](IGraph). You can get all infromation about graph using [IGraph](IGraph)  . If you need to get weight of edges, you will need to cast it to [IGraphInt](IGraphInt) or [IGraphFloat](IGraphFloat) or [IMultiGraphInt](IMultiGraphInt) or [IMultiGraphFloat](IMultiGraphFloat) depends on the situation. If you want support multigraph you need to use [IMultiGraph](IMultiGraph). [IMultiGraph](IMultiGraph) contains additional methods to use edges of multigraph. 

To create new algorithm you need to implement IAlgorithm. This interface contains two parts: 
1. [IAlgorithmEngine](IAlgorithm) - provide information about parameters and calculate result.
2. [IAlgorithmResult](IAlgorithm) - is used by [IReporter](IReporter) to generate report.

To add new algoritm you also need update [IAlgorithmFactory](IAlgorithmFactory) to add your algorithm to _CreateAlgorithm private method.

Here is detail information about base interfaces:

* [IGraph](IGraph)  
* [IAlgorithm](IAlgorithm)
* [IReporter](IReporter)
* [IEnumStrategy](IEnumStrategy)
* [IGraphInt](IGraphInt)
* [IGraphFloat](IGraphFloat)
* [IMultiGraph](IMultiGraph)
* [IMultiGraphInt](IMultiGraphInt)
* [IMultiGraphFloat](IMultiGraphFloat)
* [IAlgorithmFactory](IAlgorithmFactory)

Write [Issues](https://github.com/UnickSoft/GraphOffline/issues) to us, if you have questions.