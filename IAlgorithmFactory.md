IAlgorithmFactory is used to create new algorithms. If you know short algorithm name you can create it inside your algorithm.

* `CreateAlgorithm(const char* name, const IGraph* pGraph)` - create new algorithm by name for [pGraph](IGraph).
    
* `CreateMultiGraph(const IGraph* pGraph)` - helper method to convert [IGraph](IGraph) to [IMultiGraph](IMultiGraph).