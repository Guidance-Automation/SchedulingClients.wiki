## Methods

### TryCommit

Commit an existing job that is under assembly

<code>
ServiceOperationResult TryCommit(int jobId, out bool success, int agentId = -1)
</code>

### TryCreateJob

Creates a new job in the assembly state

<code>
ServiceOperationResult TryCreateJob(out JobData jobData)
</code>

### TryCreateListTask

Creates a new list task

<code>
ServiceOperationResult TryCreateListTask(int parentTaskId, ListTaskType listTaskType, out int listTaskId)
</code>

### TryCreateServicingTask

Creates a new servicing task

<code>
ServiceOperationResult TryCreateServicingTask(int parentListTaskId, int nodeId, ServiceType serviceType, out int serviceTaskId, TimeSpan expectedDuration = default(TimeSpan))  
</code>

### TryCreateSleepingTask

Creates a new sleeping task

<code>
ServiceOperationResult TryCreateSleepingTask(int parentListTaskId, int nodeId, out int sleepingTaskId, TimeSpan expectedDuration = default(TimeSpan))
</code>

### TryCreateMovingTask

Creates a new moving task

<code>
ServiceOperationResult TryCreateMovingTask(int parentListTaskId, int nodeId, out int moveTaskId, TimeSpan expectedDuration = default(TimeSpan))
</code>

### TryIssueDirective

Issues a new directive to a task

<code>
ServiceOperationResult TryIssueDirective(int taskId, int parameterId, byte value)
</code>
<code>
ServiceOperationResult TryIssueDirective(int taskId, int parameterId, short value)
</code>
<code>
ServiceOperationResult TryIssueDirective(int taskId, int parameterId, ushort value)
</code>
<code>
ServiceOperationResult TryIssueDirective(int taskId, int parameterId, float value)
</code>
<code>
ServiceOperationResult TryIssueDirective(int taskId, int parameterId, IPAddress value)
</code>