A data contract used for representing waypoint information along a move.

## Members

* <code>int Id</code> - Unique identifier of the waypoint within the context of the move. By default these always start at -1 and increase positively.
* <code>double X</code> - The X coordinate of the node, in meters.
* <code>double Y</code> - The Y coordinate of the node, in meters.
* <code>double HeadingRad</code> - The heading of the nodes pose, in radians. Follows the polar coordinate convention of the polar axis being horizontal and pointing to the right.