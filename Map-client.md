## Methods

### TryGetAllMoveData

Gets data on all moves on the map.

<code>
ServiceOperationResult TryGetAllMoveData(out IEnumerable<MoveData> moveData)
</code>

### TryGetAllNodeData

Gets data on all nodes on the map.

<code>
ServiceOperationResult TryGetAllNodeData(out IEnumerable<NodeData> nodeData)
</code>

### TryGetTrajectory

Gets trajectory data for a specific move.

<code>
ServiceOperationResult TryGetTrajectory(int moveId, out IEnumerable<WaypointData> waypointData)
</code>

### TryGetAllParameterData

Gets data on all parameters on the map.

<code>
ServiceOperationResult TryGetAllParameterData(out IEnumerable<ParameterData> parameterData)
</code>