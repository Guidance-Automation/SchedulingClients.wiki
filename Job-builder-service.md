The job builder service is used to create [[jobs]] for the scheduler. 

## Operation contracts

### CommitJob

Used to commit a job.

### CreateJob

Used to create a new job.

### CreateUnorderedListTask

Used to create a new unordered list task.

### CreateOrderedListTask

Used to create a new ordered list task.

### CreatePipelinedTask

Used to create a new pipelined task.

### CreateServicingTask

Used to create a new servicing task.

### CreateSleepingTask

Used to create a new sleeping task.

### CreateMovingTask

Used to create a new moving task.

### IssueEnumDirective

Used to issue an enum directive to a task.

### IssueShortDirective

Used to issue an short directive to a task.

### IssueUShortDirective

Used to issue an unsigned short directive to a task.

### IssueFloatDirective

Used to issue an float directive to a task.

### IssueIPAddressDirective

Used to issue an IP address directive to a task.

### BeginEditingJob

Pulls a job from the InProgress state to the Editing state.

### FinishEditingJob

Pulls a job from the Editing state to the InProgress state.

### BeginEditingTask

Pulls a task from the InProgress state back to Assembly for editing purposes.

### FinishEditingTask

Pulls a task that is in the Assembly state due to BeginEditingTask being called on it, or because it was just created, into its previous state. 

### FinaliseTask

Sets an OrderedListTask that is not currently finalised to be finalised, meaning that if all of its sub-tasks are completed then the OrderedListTask is completed as well. 