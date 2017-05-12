## Methods

### TryCommit

Commit an existing job that is under assembly.

<code>
ServiceOperationResult TryCommit(int jobId, out bool success, int agentId = -1)
</code>

### TryCreateJob

Creates a new job

<code>
ServiceOperationResult TryCreateJob(out JobData jobData)
</code>