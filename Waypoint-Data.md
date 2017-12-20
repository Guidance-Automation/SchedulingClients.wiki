A data contract used for representing waypoint information along a move.

## Members

### Id <string>

Unique identifier of the waypoint within the context of the move. By default these always start at -1 and increase positively.

### X <double>

The X coordinate of the node, in meters.

### Y <double>

The Y coordinate of the node, in meters.

### HeadingRad <double>

The heading of the nodes pose, in radians. Follows the polar coordinate convention of the polar axis being horizontal and pointing to the right.