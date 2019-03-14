# Events

### JobProgressUpdated

The JobProgressUpdated event fires every time a job in the system changes any part of its state. When fired, it gives a JobProgressData object which contains all the details of the job's new state. These include -

* integer AssignedAgentId
<br/>The agent assigned to this job.
* integer JobId
<br/>The Id of this job.
* Enumerated JobStatus JobStatus
<br/>The enumerated value representation of the JobStatus. This can have one of the following values - 
1. Assembly : The job is still being constructed
2. Assigning : The job is waiting for a suitable agent to be assigned to
3. Waiting : The job has been assigned but the assignee is still carrying out other work
4. InProgress : The job is being executed
5. Completed : All of the job's sub-tasks were successfully completed
6. Aborting : The assigned agent is currently completing its last instructions related to this job before it can be considered aborted
7. Aborted : The job has been aborted and none of its remaining tasks will be executed
8. Editing : The job is in an editable state and new tasks can be added to its children
9. Failing : The job is about to enter the Failed state
10. Failed : All of the job's children were failed
11. PartiallyCompleted : The job was completed with one or more of its tasks in a failed state

Use this information to determine then state of any jobs you're tracking and when new actions need to be taken.

# Methods

### TryGetJobState

Gets the state of a specific job.

<code>
ServiceOperationResult TryGetJobState(int jobId, out JobSummaryData jobSummaryData)
</code>

Call this method if you want to periodically check on the status of a job rather than subscribe to the JobProgressUpdated event. 

* The jobId argument indicates the Id of the job you want the status of.
* The jobSummaryData out argument gives you the state of the jobId you queried for, if it was valid.

### TryGetParentJobStateFromTaskId

Gets the state of a specific job from the id one of its child tasks.

<code>
ServiceOperationResult TryGetParentJobStateFromTaskId(int taskId, out JobSummaryData jobSummaryData)
</code>

This method is useful if you have created a new task or there was another task automatically created (a charge, for instance) that you want to get full details of. 

* The taskId argument determines the Id of the task to fetch the details of.
* The jobSummaryData out argument gives you the details of the parent job for the task specified.

### TryGetCurrentJobSummaryForAgentId

Gets the state of the currently active job for a given agent.

<code>
ServiceOperationResult TryGetCurrentJobSummaryForAgentId(int agentId, out JobSummaryData jobSummaryData)
</code>

This service call is very useful for determining what any given agent is currently doing. You can get all the details of its current job, or determine if it actually has one in the first place.

* The agentId argument specifies the agent to check on.
* The out argument jobSummaryData gives you the details of the job that the specified agent is currently executing.