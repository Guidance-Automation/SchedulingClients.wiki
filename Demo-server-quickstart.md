## Configure windows

Firstly, enable the [[Port sharing service]] and then lets make sure our [[firewall settings]] are set appropriately.

## Hosting a server

* Clone or download the scheduling clients repository.
* Navigate to the <code>./Demo Servers</code> directory.
* Install the most recent demo server, via <code>Scheduling Services Demo Server Installer.exe</code>
* Start *Scheduling Services Demo Server* on your local machine:

[[https://github.com/GuidanceAutomation/SchedulingClients/blob/master/_wikiAssets/_images/demoServerStartup.png|alt=Demo Server Startup]]

* Use the default IP Address of localhost (127.0.0.1), the default ports of 41916 for http and 41917 for tcp. Simply click *Start / Stop* to being hosting the endpoints.
* The control will expand to include a list box of the hosted http endpoints:

[[https://github.com/GuidanceAutomation/SchedulingClients/blob/master/_wikiAssets/_images/demoServerHosting.png|alt=Demo Server Hosting]]

* Finally confirm that the host is working by clicking on the list box button hosting the job builder service. 
* Your web browser will start, and you should see the hosted job builder service:

[[https://github.com/GuidanceAutomation/SchedulingClients/blob/master/_wikiAssets/_images/jobBuilderSvc.png|alt=Job Builder Service]]
