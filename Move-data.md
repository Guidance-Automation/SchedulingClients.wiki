A data contract used for representing information on moves within the roadmap.

## Members

* <code>int Id</code> - A unique identifier of the move.
* <code>string Alias</code> - A human readable name for the move, typically in the form {sourceNode}-{destinationNode} e.g. N2-N3.
* <code>int SourceId</code> - The id of the node this move starts at.
* <code>int DestinationId</code> - The id of the node this move ends at.
* <code>double Length</code> - The length of the move, in meters.


