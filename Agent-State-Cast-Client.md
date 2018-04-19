## Methods

### TryGetStatecastDescription

Get a cast type object describing the format of the extended data in state cast messages for a given agent.

<code>
ServiceOperationResult TryGetStatecastDescription(int agentId, out CastType statecastDescription)
</code>

### TryGetEnumStatecastParameter

Get the value of an enum specified by its alias stored in the extended data of state cast messages for a given agent.

<code>
ServiceOperationResult TryGetEnumStatecastParameter(int agentId, string parameterAlias, out byte parameterData)
</code>

### TryGetUShortStatecastParameter

Get the value of an unsigned short specified by its alias stored in the extended data of state cast messages for a given agent.

<code>
ServiceOperationResult TryGetUShortStatecastParameter(int agentId, string parameterAlias, out ushort parameterData)
</code>

### TryGetShortStatecastParameter

Get the value of a short specified by its alias stored in the extended data of state cast messages for a given agent.

<code>
ServiceOperationResult TryGetShortStatecastParameter(int agentId, string parameterAlias, out short parameterData)
</code>

### TryGetFloatStatecastParameter

Get the value of a float specified by its alias stored in the extended data of state cast messages for a given agent.

<code>
ServiceOperationResult TryGetFloatStatecastParameter(int agentId, string parameterAlias, out float parameterData)
</code>

### TryGetIPAddressStatecastParameter

Get the value of an IP address specified by its alias stored in the extended data of state cast messages for a given agent.

<code>
ServiceOperationResult TryGetIPAddressStatecastParameter(int agentId, string parameterAlias, out IPAddress parameterData)
</code>