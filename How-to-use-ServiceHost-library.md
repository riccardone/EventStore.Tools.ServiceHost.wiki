If you need a process to host one or more application service modules that interact with EventStore this library can be used for that.
I created this library to host one or more application service modules that interact with EventStore. Following Domain Driven Design principles, I usually create one or more bounded contexts that form the domain model. Each context contains the business logic of the application. In order to handle commands and events I usually create one or more Application Service that coordinates the behaviors exposed by the bounded contexts/aggregates. Those application services are listening for commands or events. 

This library offer you a process that is detached from application services. In other words, you can plug into a physical service (the host process) one or more Application Services.

TO use this library you can just install the host process and copy and paste the app services in the plugin folder. When the host service start, it discover all the available app service modules from the plugin folder and initialize and start them.

Usage

To install, start and uninstall the ServiceHost library under Windows open a windows command with administrative rights and execute the following commands depending of what you want to do:  
servicefolder\EventStore.Tools.ServiceHost install  
servicefolder\EventStore.Tools.ServiceHost start  
servicefolder\EventStore.Tools.ServiceHost uninstall  

Install using chocolately (Windows):  
choco EventStore-ServiceHost  
 
To create a Plugin/AppService you can reference in your class library project a nuget package 'EventStore.Tools.PluginModel' containing the interfaces.  
PM> Install-Package EventStore.Tools.PluginModel 

You can just copy and paste your App-Service/Plugin component (and all the related dll's from the bin folder) in the Service-Host 'Plugins' folder and restart the service.

...more documentation needed 

