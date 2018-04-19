## Methods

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

### TryResolveFaultedTask

Resolves the faulted status of a node task.

<code>
public ServiceOperationResult TryResolveFaultedTask(int taskId, out bool success)
</code>

### TryResolveFaultedJob

Resolves the faulted status of a job.

<code>
public ServiceOperationResult TryResolveFaultedJob(int jobId, out bool success)
</code>