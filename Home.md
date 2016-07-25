Welcome to the EventStore.Tools.ServiceHost wiki!

If you need a process to host one or more application service modules that interact with EventStore this library can be used for that.
I created this library to host one or more application service modules that interact with EventStore. Following Domain Driven Design principles, I usually create one or more bounded contexts that form the domain model. Each context contains the business logic of the application. In order to handle commands and events I usually create one or more Application Service that coordinates the behaviors exposed by the bounded contexts/aggregates. Those application services are listening for commands or events. 

This library offer you a process that is detached from application services. In other words, you can plug into a physical service (the host process) one or more Application Services.

TO use this library you can just install the host process and copy and paste the app services in the plugin folder. When the host service start, it discover all the available app service modules from the plugin folder and initialize and start them.

Usage

To install the ServiceHost library:

