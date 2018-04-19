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

### TryCreateUnorderedListTask

Creates a new unordered list task

<code>
ServiceOperationResult TryCreateUnorderedListTask(int parentTaskId, out int listTaskId)
</code>

### TryCreateOrderedListTask

Creates a new ordered list task

<code>
ServiceOperationResult TryCreateOrderedListTask(int parentTaskId, bool isFinalised, out int listTaskId)
</code>

### TryCreatePipelinedTask

Creates a new pipelined task

<code>
ServiceOperationResult TryCreatePipelinedTask(int parentTaskId, bool isFinalised, out int listTaskId)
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

### TryFinaliseTask

Finalises a non-finalised OrderedListTask or PipelinedTask

<code>
ServiceOperationResult TryFinaliseTask(int taskId)
</code>

### TryBeginEditingJob

Puts a job into the Editing state

<code>
ServiceOperationResult TryBeginEditingJob(int jobId)
</code>

### TryFinishEditingJob

Puts a job that was being edited back into its previous state

<code>
ServiceOperationResult TryFinishEditingJob
</code>

### TryBeginEditingTask

Puts a task into an editable state

<code>
ServiceOperationResult TryBeginEditingTask
</code>

### TryFinishEditingTask

Puts a task that was being edited back into its previous state

<code>
ServiceOperationResult TryFinishEditingTask
</code>