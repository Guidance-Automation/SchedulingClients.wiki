A data contract used for representing information on nodes within the roadmap.

## Members

* <code>int MapItemId</code> - A unique identifier of the node.
* <code>string Alias</code> - A human readable name for the node, e.g. *charge point 2* or *conveyor drop zone*. Not guaranteed to be unique. 
* <code>double X</code> - The X coordinate of the node, in meters.
* <code>double Y</code> - The Y coordinate of the node, in meters.
* <code>double HeadingRad</code> - The heading of the nodes pose, in radians. Follows the polar coordinate convention of the polar axis being horizontal and pointing to the right.
* <code>IEnumerable<ServiceType> Services</code> - An IEnumerable of the service types the node hosts.