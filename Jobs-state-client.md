## Methods

### Abort all jobs

Aborts all jobs currently in progress.

<code>
ServiceOperationResult TryAbortAllJobs(out bool success)
</code>

### Abort job

Aborts a specific job.

<code>
ServiceOperationResult TryAbortJob(int jobId, out bool success)
</code>