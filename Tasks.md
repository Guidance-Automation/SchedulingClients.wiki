Tasks are defined as components of a job which can independently succeed or fail. For example, picking stock items in a packing them in a container can consist of multiple pick tasks (pick item(s) A, pick item(s) B etc), and a single pack task.

Individual pick tasks may fail, but as long as one of the picks is successful and the container can be packed, then the job can be completed. However, the result of this is that another job may be created to rectify this situation. 

[[https://raw.githubusercontent.com/wiki/GuidanceAutomation/SchedulingClients/Node%20Task%20State%20Diagram.png|alt=Task State Machine]]

## ListTasks

A list task is a task which constitutes a list of sub tasks. The task state of a list task is determined as:

<pre><code>
if (tasks.Count == 0)
{
    return TaskStatus.Assembly;
}
else if (tasks.All(e => e.TaskStatus.InEndState()))
{
    return TaskStatus.Completed;
}
else if (tasks.Any(e => e.TaskStatus == TaskStatus.InProgress))
{
    return TaskStatus.InProgress;
}
else
{
    return TaskStatus.Unstarted;
}
</code></pre>

### Unordered List Tasks

The tasks within an unordered list task must all be completed for the list task to be complete, but can be completed in any order. 

### Ordered List Tasks

The tasks within an ordered list task must be completed sequentially. 

### Pipelined Tasks

The tasks within a pipelined task must be completed sequentially yet may have several tasks from within the pipeline in the in progress state at the same time.
