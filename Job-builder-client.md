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

### TryCreateListTask

Creates a new list task

<code>
ServiceOperationResult TryCreateListTask(int parentTaskId, bool isOrdered, out int listTaskId)
</code>

### TryCreateServicingTask

Creates a new servicing task

<code>
ServiceOperationResult TryCreateServicingTask(int parentListTaskId, int nodeId, ServiceType serviceType, out int serviceTaskId, TimeSpan expectedDuration = default(TimeSpan))  
</code>