A job represents a list of interdependent [[tasks]] than an agent is assigned to carry out. We use the term job to describe a single interdependent task set, i.e. picking multiple stock items and packing them in a container, or making a cup of tea. Making a cup of tea contains interdependent tasks (boiling a kettle, finding a mug etc) as does packing a container (finding and identifying items etc). However neither task set depends on the other, so we would always consider picking stock items and making a cup of tea to be two separate jobs.

An agent is permitted to only carry out a single job at once. 

A job has six enumerable states defined as:

* 0 = Assembly
* 1 = Assigning
* 2 = Waiting
* 3 = In Progress
* 4 = Completed
* 5 = Aborted
* 6 = Editing
* 7 = Aborting
* 8 = In Progress Under Fault
* 9 = Failure Imminent
* 10 = Failed
* 11 = Completed Under Fault
* 12 = Editing Under Fault

![Job State Machine](https://raw.githubusercontent.com/wiki/GuidanceAutomation/SchedulingClients/Job%20State%20Diagram.png)

Key:
* White = Start State
* Grey = Intermediate State
* Yellow = Terminating State (The only transition from a terminating state is to a terminal state)
* Green = Success State
* Red = Failure State
* Orange = Inconclusive State

## Job States
### Assembly

Assembly describes a job that is still under construction. I.e. a job has been created with the job builder service, but tasks are still being added to it. This is the only state in which tasks may be added.

### Assigning

Assigning describes a job that is has all the tasks added to it, but currently has no agent assigned to carry it out. An example of this would be a job in a job pool that can be assigned to any agent in the future.

### Waiting

Waiting describes a job that is assigned to a specific agent, but has not yet been started. An agent may have multiple waiting jobs against it.

### InProgress

InProgress describes a job that an agent is actively pursuing. 

### Complete

Complete describes a job that has been successfully completed.

### Aborted

Aborted describes a job that was aborted. A job can be aborted in any state other that completion and those listed as under fault (as attempting an abort in such a state will cause the job to be consider as failed instead of aborted). 

### Editing

The job is being edited after it has been committed (To distinguish it from assembly). Jobs that are being edited will not allow for any new node tasks to be worked on for as long as they are in an editing state.

### InProgressUnderFault
Similar to the in progress state, except some form of fault has occurred while carrying out the job. By default, when a task is flagged with a fault, so too is the job the task is part of and each must be dealt with individually.

### FailureImminent
An abort attempt has been made while the job has a fault, indicating the fault is severe enough to consider the job failed. Since it is impossible to reverse the indication of failure via an abort attempt, this state purely serves to describe a job that still has some part of it being carried out, but is doomed to be considered failed sooner or later.

### Failed
An abort attempt was made against the job while it had a fault, indicating the fault was severe enough to consider the job failed.

### CompletedUnderFault
Similar to the completed state, except some form of fault has occurred while carrying out the job. By default, when a task is flagged with a fault, so too is the job the task is part of and each must be dealt with individually. Because moNitrav cannot determine whether or not the fault is severe enough to distinguish between whether the job is completed or failed, this state is not a terminal state, and requires some kind of external action to make this decision, either by resolving the fault to indicate success or aborting the job to indicate failure.

### EditingUnderFault
Similar to the editing state, except some form of fault has occurred while carrying out the job. By default, when a task is flagged with a fault, so too is the job the task is part of and each must be dealt with individually.
