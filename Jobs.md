A job represents a list of interdependent [[tasks]] than an agent is assigned to carry out. We use the term job to describe a single interdependent task set, i.e. picking multiple stock items and packing them in a container, or making a cup of tea. Making a cup of tea contains interdependent tasks (boiling a kettle, finding a mug etc) as does packing a container (finding and identifying items etc). However neither task set depends on the other, so we would always consider picking stock items and making a cup of tea to be two separate jobs.

An agent is permitted to only carry out a single job at once. 

A job has six enumerable states defined as:

* 0 = Assembly
* 1 = Assigning
* 2 = Waiting
* 3 = InProgress
* 4 = Complete
* 5 = Aborted