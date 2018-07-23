Tasks are defined as components of a job which can independently succeed or fail. For example, picking stock items in a packing them in a container can consist of multiple pick tasks (pick item(s) A, pick item(s) B etc), and a single pack task.

Individual pick tasks may fail, but as long as one of the picks is successful and the container can be packed, then the job can be completed. However, the result of this is that another job may be created to rectify this situation. 

[[https://raw.githubusercontent.com/wiki/GuidanceAutomation/SchedulingClients/Node%20Task%20State%20Diagram.png|alt=Task State Machine]]

Key:
* White = Start State
* Grey = Intermediate State
* Yellow = Terminating State (The only transition from a terminating state is to a terminal state)
* Green = Success State
* Red = Failure State
* Orange = Inconclusive State

## Node Task States
### Unstarted
The node task has not been started yet.
### In Progress
The node task is in progress and is running under normal operation.
### Completed
The node task has been completed under normal operation.
### Attempting Abort
Currently attempting to abort the node task. If the abort attempt is successful, will transition to awaiting abort, otherwise will transition back to in progress.
### Awaiting Abort
If an abort attempt was successful (i.e. If at least one instruction was aborted as a result of the attempt) there may still be instructions that have been committed to a vehicle controller and therefore must be carried out before the task can reach a terminal state.
### Aborted
The node task has been completed with at least one of its instructions having been aborted.
### In Progress Under Fault
The node task is in progress, however, some kind of fault has occurred during operation.
### Completed Under Fault
The node task has been completed, however, some kind of fault has occured during operation. Because the severity of the fault cannot be determined by moNitrav, it cannot be determined whether or not the node task shoud be considered complete or failed. This should be indicated either by resolving the fault to make the node task completed, or aborting the node task so that it be considered failed.
### Attempting Early Failure
When an abort is attempted when the node task in question has a fault, it is considered an attempt at early failure. In other words, the abort indicates that the fault is catastrophic enough that an abort is required, and therefore the node task should be considered failed regardless of whether or not it is possible to abort any of the node task's instructions. If one wishes to abort the node task for reasons other than the fault (e.g. Wanting to re-route an AGV), then the node task's fault should be resolved and then the node task aborted in order to distinguish, failure resulting from a fault from aborting due to unrelated reasons. Finally, in terms of transitions from this state, should it be possible to abort at least one of the node task's instructions, the node task will transition into awaiting early failure, otherwise it will transition into awaiting failure. In both cases the simple attempt of the abort indicates the fault is severe enough to consider the node task failed, the "early" status simply indicates that some of the node task's instructions were successfully aborted and therefore the node task will finish "earlier" than usual.
### Awaiting Early Failure
An abort attempt was made while the node task was in progress under fault and some of the instructions of the node task were successfully aborted. The node task will remain in this state while remaining instructions for the node task are carried out at which point the node task will be considered failed.
### Awaiting Failure
An abort attempt was made while the node task was in progress under fault and none of the instructions of the node task could be aborted. The node task will remain in this state while remaining instructions for the node task are carried out at which point the node task will be considered failed.
### Failed
At some point while carrying out the node task a fault occured and the fault was severe enough for the node task to be considered failed, therefore an abort attempt was made against the node task to indicate this, setting the node task on the path to eventually reach this terminal state.

## List Tasks

A list task is a task which constitutes a list of sub tasks. The task state of a list task is determined as:

<pre><code>
if (Tasks.Any() && Tasks.All(t => t.TaskStatus.InTerminalState()))
{
    if (IsFinalised)
    {
        return TaskStatus.Completed;
    }
    else
    {
        if (Editing)
        {
            return TaskStatus.Editing;
        }
        else
        {
            return TaskStatus.PendingFurtherInstruction;
        }
    }
}
else
{
    if (Tasks.All(t => t.TaskStatus.InPreparationState()))
    {
        if (Editing)
        {
            return TaskStatus.Assembly;
        }
        else
        {
            return TaskStatus.Unstarted;
        }
    }
    else
    {
        if (Editing)
        {
            return TaskStatus.Editing;
        }
        else
        {
            return TaskStatus.InProgress;
        }
    }
}
</code></pre>

### Unordered List Tasks

The tasks within an unordered list task must all be completed for the list task to be complete, but can be completed in any order. 

### Ordered List Tasks

The tasks within an ordered list task must be completed sequentially. 

### Pipelined Tasks

The tasks within a pipelined task must be completed sequentially yet may have several tasks from within the pipeline in the in progress state at the same time.
