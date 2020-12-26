IEnumStrategy is used to enumirate all nodes/edges in graph. You don't need create own Depth-first search algorithm. You can call [IGraph](IGraph) method `ProcessDFS(IEnumStrategy* pEnumStrategy, ObjectId startedNode)`. You should pass your implementation of IEnumStrategy and first node.

    // Default enum strategy.
    // DES_NONE - has no default enum strategy.
    // DES_NODE - will enum nodes only one time.
    // DES_EDGE - will enum edge only one time.
* DefaultEnumStrategy - enum of {DES_NONE = 0, DES_NODE, DES_EDGE};
    
    // We started process this node.
    virtual void StartProcessNode(ObjectId nodeId) = 0;
    // @return true if we need to process this child node.
    virtual bool NeedProcessChild(ObjectId nodeId, ObjectId childId, ObjectId edgeId) = 0;
    // We finish process this node.
    virtual void FinishProcessNode(ObjectId nodeId) = 0;
    // Default Strategy.
    virtual DefaultEnumStrategy GetDefaultStrategy() = 0;
    
    // We started process this edge.
    virtual void StartProcessEdge(ObjectId edgeId) = 0;
    // We finish process this edge.
    virtual void FinishProcessEdge(ObjectId edgeId) = 0;
    
    virtual ~IEnumStrategy() {}
};