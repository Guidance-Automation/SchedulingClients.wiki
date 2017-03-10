A job represents a list of interdependent [[tasks]] than an agent is assigned to carry out. We use the term job to describe a single interdependent task set, i.e. picking multiple stock items and packing them in a container, or making a cup of tea. Making a cup of tea contains interdependent tasks (boiling a kettle, finding a mug etc) as does packing a container (finding and identifying items etc). However neither task set depends on the other, so we would always consider picking stock items and making a cup of tea to be two separate jobs.

An agent is permitted to only carry out a single job at once. 

A job has six enumerable states defined as:

* 0 = Assembly
* 1 = Assigning
* 2 = Waiting
* 3 = InProgress
* 4 = Complete
* 5 = Aborted

## Assembly

Assembly describes a job that is still under construction. I.e. a job has been created with the job builder service, but tasks are still being added to it. This is the only state in which tasks may be added.

## Assigning

Assigning describes a job that is has all the tasks added to it, but currently has no agent assigned to carry it out. An example of this would be a job in a job pool that can be assigned to any agent in the future.

## Waiting

Waiting describes a job that is assigned to a specific agent, but has not yet been started. An agent may have multiple waiting jobs against it.

## InProgress

InProgress describes a job that an agent is actively pursuing. 

## Complete

Complete describes a job that has been successfully completed.

## Aborted

Aborted describes a job that was aborted. A job can be aborted in any state other that completion. 