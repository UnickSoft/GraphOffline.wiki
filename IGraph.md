Description of IGraph interface

    // Get Nodes count.
    virtual IndexType GetNodesCount() const = 0;
    // Get Edges count.
    virtual IndexType GetEdgesCount() const = 0;
    // Get node of this graph.
    virtual ObjectId GetNode(IndexType index) const = 0;
    // Get node by id.
    virtual ObjectId GetNode(const char* nodeId) const = 0;
    // Return edge Id
    virtual ObjectId GetEdge(ObjectId source, ObjectId target) const = 0;
    // Get connected graph count.
    virtual IndexType GetConnectedNodes(ObjectId source) const = 0;
    // Get connected graph for this graph.
    virtual ObjectId GetConnectedNode(ObjectId source, IndexType index) const = 0;
    // Is edge exists.
    virtual bool AreNodesConnected(ObjectId source, ObjectId target) const = 0;
    // Return graph string Id.
    virtual bool GetNodeStrId(ObjectId node, char* outBuffer, IndexType bufferSize) const = 0;
    // Return edge string Id.
    virtual bool GetEdgeStrId(ObjectId edge, char* outBuffer, IndexType bufferSize) const = 0;
    // Is edge exists in input graph. It is not the same with AreNodesConnected.
    virtual bool IsEgdeExists(ObjectId source, ObjectId target, bool onlyInSourceGraph = true) const = 0;
    // Get weight real type
    virtual EdgeWeightType GetEdgeWeightType() const = 0;
    // Create copy of graph.
    virtual IGraph* MakeBaseCopy(GraphCopyType type) const = 0;
    // Has directed edges or not.
    virtual bool HasDirected() const = 0;
    // Has undirected edges or not.
    virtual bool HasUndirected() const = 0;
    // Has multi graph
    virtual bool IsMultiGraph() const = 0;
    // Run DFS and call callbacks.
    virtual void ProcessDFS(IEnumStrategy* pEnumStrategy, ObjectId startedNode) const = 0;
    // Remove edge from Graph. For undirected Graph it removes source -> target or target -> source
    virtual void RemoveEdge(ObjectId source, ObjectId target) = 0;
    // How many nodes are source for this node.
    virtual IndexType GetSourceNodesNumber(ObjectId source) = 0;
    // Add edge
    virtual bool AddEdge(ObjectId source, ObjectId target, bool direct, const FloatWeightType& weight) = 0;
    // Add node
    virtual ObjectId AddNode(bool fake) = 0;
    // Is fake node or not.
    virtual bool IsFakeNode(ObjectId source) = 0;
    // Return graph struct
    virtual const char* PrintGraph() = 0;
