IGraphFloat adds methods to get float weight of edges for [IGraph](IGraph). Cast to this interface only if [IGraph](IGraph)'s method GetEdgeWeightType returns WT_FLOAT.

* `GetEdgeWeight(ObjectId source, ObjectId target)` - return weight of edge from source to target.

* `MakeCopy(GraphCopyType type)` - make correct copy of IGraphFloat.