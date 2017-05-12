## Methods

### TryGetAllMoveData

Gets data on all moves in the roadmap.

<code>
ServiceOperationResult TryGetAllMoveData(out IEnumerable<MoveData> moveData)
</code>

### TryGetAllNodeData

Gets data on all nodes in the roadmap.

<code>
ServiceOperationResult TryGetAllNodeData(out IEnumerable<NodeData> nodeData)
</code>

### TryGetMappingKeyCardSignature

Gets the unique byte code for this roadmap instance.

<code>
ServiceOperationResult TryGetMappingKeyCardSignature(out byte[] signature)
</code>

### TryGetTrajectory

Gets trajectory data for a specific move.

<code>
ServiceOperationResult TryGetTrajectory(int moveId, out IEnumerable<WaypointData> waypointData)
</code>