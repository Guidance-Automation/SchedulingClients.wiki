A data contract used for representing information on nodes within the roadmap.

## Members

### MapItemId <int>

A unique identifier of the node.

### Alias <string>

A human readable name for the node, e.g. *charge point 2* or *conveyor drop zone*. Not guaranteed to be unique. 

### X <double>

The X coordinate of the node, in meters.

### Y <double>

The Y coordinate of the node, in meters.

### HeadingRad <double>

The heading of the nodes pose, in radians. Follows the polar coordinate convention of the polar axis being horizontal and pointing to the right.

### Services IEnumerable<ServiceType>

An IEnumerable of the service types the node hosts.