## Methods

### TryGetJobState

Gets the state of a specific job.

<code>
ServiceOperationResult TryGetJobState(int jobId, out JobStateData jobState)
</code>

### TryAbortAllJobs

Aborts all jobs currently in progress.

<code>
ServiceOperationResult TryAbortAllJobs(out bool success)
</code>

### TryAbortJob

Aborts a specific job.

<code>
ServiceOperationResult TryAbortJob(int jobId, out bool success)
</code>

### TryGetActiveJobIdsForAgent

Gets the active job ids for a specific agent.

<code>
ServiceOperationResult TryGetActiveJobIdsForAgent(int agentId, out IEnumerable<int> jobIds)
</code>