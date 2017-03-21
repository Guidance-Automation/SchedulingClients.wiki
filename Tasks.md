Tasks are defined as components of a job which can independently succeed or fail. For example, picking stock items in a packing them in a container can consist of multiple pick tasks (pick item(s) A, pick item(s) B etc), and a single pack task.

Individual pick tasks may fail, but as long as one of the picks is successful and the container can be packed, then the job can be completed. However, the result of this is that another job may be created to rectify this situation. 

[[https://github.com/GuidanceAutomation/SchedulingClients/blob/master/_wikiAssets/_images/taskStateMachine.png|alt=Task State Machine]]