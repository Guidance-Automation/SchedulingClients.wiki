A data contract used for representing information on moves within the roadmap.

## Members

### Id <int>

A unique identifier of the move.

### Alias <string>

A human readable name for the move, typically in the form {sourceNode}-{destinationNode} eg, N2-N3.

### SourceId <int>

The id of the node this move starts at.

### DestinationId <int>

The id of the node this move ends at.

### Length <double>

The length of the move, in meters.


