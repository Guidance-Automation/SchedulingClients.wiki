# Methods

### TryGetJobState

Gets the state of a specific job.

<code>
ServiceOperationResult TryGetJobState(int jobId, out JobStateData jobState)
</code>

### TryGetParentJobStateFromTaskId

Gets the state of a specific job form the id one of its child tasks.

<code>
ServiceOperationResult TryGetParentJobStateFromTaskId(int jobId, out JobStateData jobState)
</code>