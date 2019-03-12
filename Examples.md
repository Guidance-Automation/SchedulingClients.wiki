# Basic Injection

## Scenario Description
I want a vehicle to drive to a servicing node at #N42 for an operator to put a box on it, then for that vehicle to drive away to a dropping point at #N86 once the box has been put on it.

## Scheduling Client Calls
The first action should be to create a fresh job:

<code>TryCreateJob(out jobData)</code>

I'll then hold the new job data for further use.

Next, I want to create a servicing task at the picking point.

<code>TryCreateServicingTask(jobData.RootOrderedListTaskId, 42, ServiceType.ManualLoadHandling, out pickTaskId)</code>

I also already know where the drop will take place, so I'll add that task now as well.

<code>TryCreateServicingTask(jobData.RootOrderedListTaskId, 86, ServiceType.ManualLoadHandling, out pickTaskId)</code>

I've added all the tasks needed to complete this work, so I'll commit the job to the scheduler now. I won't use a particular agentId argument because I want moNitrav to decide which agent can most efficiently handle this work.

<code>TryCommit(jobData.JobId, out success)</code>

If <code>success</code> comes back false, I can then handle that in whatever way I choose. 

Now, my vehicle's controller software won't know when the pick or drop is done - in this example, my vehicles all have a button on them that an operator can push once a manual load handling task is completed. In my software, I can respond to this button being pushed by using the ServicingClient to tell moNitrav that the vehicle has completed its work at the pick or drop point when the button is pushed:

<code>TrySetServiceComplete(pickTaskId, out success)</code>

After this is done, the job will be fully completed and the vehicle will be available for more work.

# Destination Change Scenario

## Scenario Description
I know the location of my vehicle's pick at #N42, but I don't know where the vehicle should drop the item until after it has performed the pick. In this case, I should use Await tasks and job/task editing to accomplish what I want.

## Scheduling Client Calls
First, I'll create my job and the Servicing tasks to perform the pick (in this case, my vehicle has an automatic picking mechanism and the controller knows when the pick is complete):

<code>
TryCreateJob(out jobData)</code><br/>
<code>
TryCreateServicingTask(jobData.RootOrderedListTaskId, 42, ServiceType.Execution, out pickTaskId)
</code>
<br/>
In addition, I need to issue a directive to tell the vehicle to actually do a dock at this location - I set my map up so that a vehicle doesn't have to dock at this location, but I want it to as part of this task so I'll issue that directive now (note that in this example, my example DockType parameter is encapsulated as an enumerated value, but needs to be submitted to the scheduler as a raw byte):

<code>
TryIssueDirective(pickTaskId, "DockType", 1)
</code><br/>

Next, I need to create an Await task at a node that is positioned **before any of the possible drop nodes.** This way, the vehicle will attempt to drive to the awaiting location until such a time that new work is added to the job, in which case it will move on from the awaiting location and perform any new tasks.

<code>TryCreateAwaitingTask(jobData.RootOrderedListTaskId, 13, out awaitTaskId)</code><br/>

Now, by listening to updates on the TaskStatusClient, I can check for if any task updates that come through have an Id mathcing my stored pickTaskId, and if that job has been completed. At this point, I know where the vehicle needs to drop the item it picked (my goods management system has told my middleware system where to drop the particular item that was picked) so I can now edit my job and task to include the known drop location at #N23 using the following calls:

<code>
TryBeginEditingJob(jobData.JobId)
</code><br/>
<code>
TryBeginEditingTask(jobData.RootOrderedListTaskId)
</code><br/>
<code>
TryCreateServicingTask(jobData.RootOrderedListTaskId, 23, ServiceType.Execution, out dropTaskId)
</code><br/>
<code>
TryIssueDirective(dropTaskId, "DockType", 2)
</code><br/>
<code>
TryFinishEditingTask(jobData.RootOrderedListTaskId)
</code><br/>
<code>
TryFinishEditingJob(jobData.JobId)
</code><br/>

Now that I've finished editing my job with the new task, the Await task I created before will be completed automatically and the vehicle will proceed to perform the new servicing task that I created and issued a directive for.

# Conveyor Scenario
![Conveyor Scenario Image](https://github.com/GuidanceAutomation/SchedulingClients/wiki/ConveyorScenario.png)

## Scenario Description
In this scenario, we wish to create a job to have an AGV drive under a drop off conveyor to collect a box full of goods and then take the box to a final destination, where the box will be removed.

The conveyor has a virtual traffic light associated with it, informing AGVs waiting for a box whether they may proceed or not. However, provided an AGV does not have a collection to perform, the AGV should proceed through the conveyor section without slowing down.

## Scheduling Client Calls
First we create a new job:

<pre>TryCreateJob(out jobData);</pre>

Next we create a pipelined task. Pipelined tasks are made up purely of move tasks and allow for the waypoints relating to several successive move tasks to be placed in the vehicle's buffer. By doing this we can ensure that the AGV will never slow down due to a lack of waypoints.

<pre>TryCreatePipelinedTask(jobData.RootOrderedListTaskId, out pipelinedListTaskId);</pre>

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