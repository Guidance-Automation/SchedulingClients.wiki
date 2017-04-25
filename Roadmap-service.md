## Operation contracts

### GetAllMoveData

Gets [[MoveData]] for every move in the roadmap.

<code>IEnumerable<MoveData> moveData= GetAllMoveData();</code>

### GetAllNodeData

Gets [[NodeData]] for every node in the roadmap. 

<code>IEnumerable<NodeData> nodeData = GetAllNodeData();</code>

### GetMappingKeyCardSignature()

<code>byte[] bytes = GetMappingKeyCardSignature();</code>

Gets an array of bytes unique to the current configuration of the roadmap. If any serializable component of the roadmap changes (e.g. aliases of components, poses of nodes, moves) this will change. Effectively a checksum on the roadmap.

### GetTrajectory()

Gets [[WaypointData]] for a specific move in the roadmap.

<code>IEnumerable<WaypointData> waypointData = GetTrajectory(int moveId);</code>