## Methods

Note that all calls to the JobBuilderClient return a ServiceOperationResult object. This object will tell you if the call was successful and, if it wasn't, if the error was client- or service-side, among other things.

### TryCommit

Commit an existing job that is under assembly

<code>
ServiceOperationResult TryCommit(int jobId, out bool success, int agentId = -1)
</code>
<br/>
When you've finished adding all the necessary tasks to a job, Committing that job is the last thing to do. When a job is committed using this method, all of its subtasks are pulled out of the Editing state automatically and the job is cleared for assignment. 

* The jobId argument refers to the Id of the job you want to commit.
* The out argument Success tells you whether or not the commitment was successful.
* The agentId argument allows you to designate a specific agent to perform the job you're committing. If you want moNitrav to choose the most efficient agent to carry out the work, you don't need to specify this argument.

### TryCreateJob

Creates a new job in the assembly state

<code>
ServiceOperationResult TryCreateJob(out JobData jobData)
</code>
<br/>
Calling this will create a new, clean job to work with. The job will begin in the editing state and not ready for assignment. When injecting work, this method should be your first call. 

Note that every job contains an ordered list task by default, known as the rootOrderedListTask - this is where any additional tasks that you want to be completed will be added.

* The out argument jobData contains information about the job created - its Id and its root ordered list task's Id being the most important.

### TryCreateUnorderedListTask

Creates a new unordered list task

<code>
ServiceOperationResult TryCreateUnorderedListTask(int parentTaskId, out int listTaskId)
</code>
<br/>
A list task is a container for other types of task. With an unordered list task, moNitrav has the freedom to choose which order to perform the subtasks based on what would be most efficient. 

* The parentTaskId argument specifies what list task should be this task's parent.
* The out argument listTaskId tells you the Id of the new unordered list task so that you can add more tasks to it. 

### TryCreateOrderedListTask

Creates a new ordered list task

<code>
ServiceOperationResult TryCreateOrderedListTask(int parentTaskId, bool isFinalised, out int listTaskId)
</code>
<br/>
An ordered list task is another container for other types of task, but moNitrav will complete these tasks in the order that they were added, regardless of if there is a more efficient way to perform them. 

* The parentTaskId argument specifies the parent of this task.
* **The isFinalised argument is deprecated.** Please always use <code>True</code> for this argument - refer to TryCreateAwaitTask for a way of create a list to tasks that won't be completed when all of its subtasks are completed.
* The out argument listTaskId tells you the Id of the new ordered list task so that you can add more tasks to it. 

### TryCreatePipelinedTask

Creates a new pipelined task

<code>
ServiceOperationResult TryCreatePipelinedTask(int parentTaskId, bool isFinalised, out int listTaskId)
</code>
<br/>
A pipelined task is a unique type of list task that forces moNitrav to give all of the information about all of the subtasks to the assigned vehicle at once before the vehicle is allowed to proceed. For situations where strictly timed sequencing is necessary, a pipelined task can be useful but ordered and unordered list tasks will usually be enough for most applications.

* The parentTaskId argument specifies the parent of this task.
* **The isFinalised argument is deprecated.** Please always use <code>True</code> for this argument - refer to TryCreateAwaitTask for a way of create a list to tasks that won't be completed when all of its subtasks are completed.
* The out argument listTaskId tells you the Id of the new pipelined task so that you can add more tasks to it. 

### TryCreateServicingTask

Creates a new servicing task

<code>
ServiceOperationResult TryCreateServicingTask(int parentListTaskId, int nodeId, ServiceType serviceType, out int serviceTaskId, TimeSpan expectedDuration = default(TimeSpan))  
</code>
<br/>
Servicing tasks allow for more complicated behaviours of a vehicle at a given position. For example, servicing tasks can be used for load handling, charging and fault handling to name a few applications. They also allow for the use of directives which are covered further down this page. 

* The parentListTaskId argument specifies the parent of this task.
* The nodeId argument specifies the node at which this service will take place.
* The serviceType argument specifies the type of service that will take place here. In most cases, <code>ServiceType.Execution</code> will be what is required since this is the service type that allows for directives to be used. 
* The out argument serviceTaskId tells you the Id of the task that is created via this call.
* The expectedDuration argument allows you to input an estimation of how long this service will take. The scheduler can take this value into account when routing other jobs around it.

### TryCreateSleepingTask

Creates a new sleeping task

<code>
ServiceOperationResult TryCreateSleepingTask(int parentListTaskId, int nodeId, out int sleepingTaskId, TimeSpan expectedDuration = default(TimeSpan))
</code>
<br/>
Sleeping tasks move a vehicle to the specified node and then has them wait there for the specified amount of time. These can be useful for giving operators enough time to move out of the way of a vehicle they've been picking onto when they've finished their job.

* The parentListTaskId argument specifies the parent of this task.
* The nodeId argument specifies the node at which this sleep will take place.
* The out argument sleepingTaskId tells you the Id of the task that is created via this call.
* The expectedDuration argument allows you to specify exactly how long the vehicle should sleep for. 

### TryCreateMovingTask

Creates a new moving task

<code>
ServiceOperationResult TryCreateMovingTask(int parentListTaskId, int nodeId, out int moveTaskId)
</code>
<br/>
A moving task simply moves a vehicle to the specified node and then marks the task as complete - there is no additional work to be done with a moving task unless that work is set statically on the map.

* The parentListTaskId argument specifies the parent of this task.
* The nodeId argument specifies the node to move to.
* The out argument moveTaskId tells you the Id of the task that is created via this call.

### TryCreateAwaitingTask

Creates a new awaiting task

<code>
ServiceOperationResult TryCreateAwaitingTask(int parentListTaskId, int nodeId, out int awaitTaskId)
</code>
<br/>
An awaiting task will not be completed even if the vehicle reaches the specified node, and **can only be added to an ordered list task**. If any tasks exist within the parent list task after the await task, then the await task will be automatically completed so that the other work can be done. 

These tasks are useful when, for example, the picking locations for a vehicle are known but the dropping locations are not known at the time of job creation. An awaiting task can be used to hold the job before the final destination is known. Then, when the final destination is known, the await task will be completed by default and the other tasks added will be performed. 

See the BeginEditingJob/BeginEditingTask listings below for information on how to use Await tasks effectively.

* The parentListTaskId argument specifies the parent of this task.
* The nodeId argument specifies the node to await at.
* The out argument awaitTaskId tells you the Id of the task that is created via this call.

### TryIssueDirective

Issues a new directive to a task

<code>
ServiceOperationResult TryIssueDirective(int taskId, string parameterAlias, byte value)
</code>
<br/>
<code>
ServiceOperationResult TryIssueDirective(int taskId, string parameterAlias, short value)
</code>
<br/>
<code>
ServiceOperationResult TryIssueDirective(int taskId, string parameterAlias, ushort value)
</code>
<br/>
<code>
ServiceOperationResult TryIssueDirective(int taskId, string parameterAlias, float value)
</code>
<br/>
<code>
ServiceOperationResult TryIssueDirective(int taskId, string parameterAlias, IPAddress value)
</code>
<br/><br/>
Directives allow for dynamic behaviour of a vehicle to occur. Directives are used in conjunction with servicing tasks. In order to use a directive, that directive needs to be enabled on the particular node you're servicing at by editing the parameter modifiers of that node.

Directives are useful because you may want a vehicle to perform a pick action at a node sometimes, but not always - for example, if that node is partway down an aisle in a warehouse, you don't want to perform a pick at every possible picking point on the way there. Instead of setting those picks statically on the map, directives can be set on the servicing tasks at those points as and when they are needed. 

Directives can only be issued on ServicingTasks where the service is taking place at a node where the particular parameter you want to issue a directive for is enabled.

* The taskId argument specifies the servicing task that you are issuing the directive to. Note that for this to work properly, the directive you're assigning **must** be enabled at the node you're servicing.
* The parameterAlias argument specifies the name of the parameter for which you are issuing a directive - for example, <code>"dockType"</code>. 
* The value argument determines what value to issue as part of this directive - for instance, you might issue a "height" directive as <code>1000</code>, or an "address" directive as <code>IPAddress.Parse("192.66.1.95")</code>.

### TryBeginEditingJob

Puts a job into the Editing state

<code>
ServiceOperationResult TryBeginEditingJob(int jobId)
</code>
<br/>
In order to work with Await tasks properly, the editing of jobs and their subtasks will be necessary. In the example of performing a pick, then awaiting for the drop destination to be known, the vehicle might arrive at the await node and stay there. Once we know the destination of the drop, we should call TryBeginEditingJob, then TryBeginEditingTask on any list tasks that contain the tasks being performed/added. 

Once these things are in the editing state, we can then add new tasks to the lists as normal, and once those tasks are in place, we can then call TryFinishEditingTask on any tasks we previously put into editing and TryFinishEditingJob once that's done. Then, the job will continue to be executed. 

* The jobId argument specifies the Id of the job to pull into the Editing state, allowing new tasks to be added to its subtasks.

### TryFinishEditingJob

Puts a job that was being edited back into its previous state

<code>
ServiceOperationResult TryFinishEditingJob(int jobId)
</code>
<br/>
Call this once all new tasks are added and all sub-list tasks have been pulled out of the editing state. This will put the job back into a state where the new subtasks can be executed. 

* The jobId argument specifies the Id of the job to be put back into execution.

### TryBeginEditingTask

Puts a list task into an editable state

<code>
ServiceOperationResult TryBeginEditingTask(int taskId)
</code>
<br/>
As detailed above, new tasks can't be added to a list task that's in progress unless that task is put into the editing state using this service call. All parent list tasks and the parent job need to be put into the editing state first.

* The taskId argument specifies the Id of the list task to pull into the editing state.

### TryFinishEditingTask

Puts a list task that was being edited back into its previous state

<code>
ServiceOperationResult TryFinishEditingTask(int taskId)
</code>
<br/>
When you've finished adding new tasks to a list task in the editing state, call this method to pull that list back into a state where its subtasks can be executed.

* The taskId argument specifies the Id of the list task to pull back into an executing state.