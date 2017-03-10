A datacontract used for representing information on Nodes within the roadmap.

## Members

### Alias <string>

A human readable name for the node, e.g. *charge point 2* or *conveyor drop zone*. Not guaranteed to be unique. 

### HeadingRad <double>

The heading of the nodes pose, in radians. Follows the polar coordinate convention of the polar axis being horizontal and pointing to the right. 

### MapItemId <int>

A unique identifier of the node.

### Services IEnumerable<ServiceType>

An IEnumerable of the service types the node hosts.

### X <double>

The X coordinate of the node, in meters.

### Y <double>

The Y coordinate of the node, in meters.