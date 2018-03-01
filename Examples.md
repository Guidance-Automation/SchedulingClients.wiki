# Conveyor Scenario
![Conveyor Scenario Image](https://github.com/GuidanceAutomation/SchedulingClients/wiki/ConveyorScenario.png)

## Scenario Description
In this scenario, we wish to create a job to have an AGV drive under a drop off conveyor to collect a box full of goods and then take the box to a final destination, where the box will be removed.

The conveyor has a virtual traffic light associated with it, informing AGVs waiting for a box whether they may proceed or not. However, provided an AGV does not have a collection to perform, the AGV should proceed through the conveyor section without slowing down.

## Scheduling Client Calls
First we create a new job:

<pre>TryCreateJob(out jobData);</pre>

Next we create a pipelined task. Pipelined tasks are made up purely of move tasks and allow for the waypoints relating to several successive move tasks to be placed in the vehicle's buffer. By doing this we can ensure that the AGV will never slow down due to a lack of waypoints.

<pre>TryCreateListTask(jobData.OrderedListTaskId, ListTaskType.Pipelined, out pipelinedListTaskId);</pre>

Now we want to add a move tasks to send the AGV to the traffic light for the conveyor (Node 2) and then to its final destination (Node 4).

<pre>
TryCreateMovingTask(pipelinedListTaskId, 2, out collectionMoveTaskId);
TryCreateMovingTask(pipelinedListTaskId, 4, out destinationMoveTaskId);
</pre>

In order to have the vehicle perform the necessary actions for a successful collection at node 2, the AGV must know it needs to prepare for a collection at node 2, this is achieved through the use of a directive. Byte values are used to store the values for enumerator parameters (Parameters describe the type of data an AGV can receive). In this case, for the sake of simplicity we will assume the enumerator value representing a collection preparation is 16 and the parameter it is relevant to has the parameter id of 0.

<pre>
TryIssueDirective(colletionMoveTaskId, 0, 16);
</pre>

Finally we can commit the job, ready for it to be scheduled for an agent (Agents are almost always AGVs) to handle.

<pre>
TryCommit(jobData.JobId, out success);
</pre>