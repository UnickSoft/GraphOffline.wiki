Algorithm is inherited from IAlgorithmEngine and IAlgorithmResult.

## IAlgorithmEngine


*  `GetFullName()` - return full name if algorithm.

*  `GetShortName()` - return short name of algorithm.

* `EnumParameter(IndexType index, AlgorithmParam* outParamInfo)` - enumerate parameters. Return true if parameter with index exists. Also it fill [AlgorithmParam](outParamInfo).

* `SetParameter(const AlgorithmParam* param)` - program passes parameter value for algorithm calculation using this method. See more about [AlgorithmParam](AlgorithmParam).

* `SetGraph(const IGraph* pGraph)` - program passes graph to alorithm using this method.

* `Calculate()` - program call this method and algorithm calculates retuls in this method. It should return true if calcualtion was success.

* `SetAlgorithmFactory(const IAlgorithmFactory* pAlgorithmFactory)` - program passes algorithm factory. Algoritm can create other algorithm for calculating.

* `IsSupportMultiGraph()` - return true if algorithm supports calcualtion for [multigraph](https://en.wikipedia.org/wiki/Multigraph).