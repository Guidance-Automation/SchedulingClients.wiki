The net.tcp port sharing service enables net.tcp ports to be shared across multiple user processes.

The [MSDN documentation](https://msdn.microsoft.com/en-us/library/ms734772(v=vs.110).aspx) provides a detailed overview and also includes [includes instructions on how to enable the net.tcp port sharing service](https://msdn.microsoft.com/en-us/library/ms733925(v=vs.110).aspx).

As a quick summary to the official instructions:

* Run services by typing *services.msc* into the search box and pressing *Enter*.
* Scroll through the list of services and find the *Net.TCP Port Sharing Service*.
* Set the *Startup Type* to *Manual* in the drop down control. 
* Click on *Apply*.
* Close the *Services* dialog.

You have now tcp port sharing, enabling multiple tcp serivces to be hosted on the same endpoint. 

