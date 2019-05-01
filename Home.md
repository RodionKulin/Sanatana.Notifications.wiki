Welcome to the Sanatana.Notifications wiki!

## What is Sanatana.Notifications?<br/>
-It is a pipeline that receives event data to construct and send dispatches to subscribers.<br/>
-Supported types of dispatches are Email, SMS, mobile push notification, stored in database notification, http call, you name it. Any type can be supported as extension.<br/>
-Can be embedded as a library to existing application or run hosted as a service.<br/>
-NET standard 2.0 version, so it can be used in both NET environments: Full, Core.<br/>
-Available on nuget https://www.nuget.org/packages/Sanatana.Notifications/

## Database structure
Sanatana.Notifications provide following database structure:<br/>
-Subscribers settings;<br/>
-Templates used to create dispatches;<br/>
-Events and dispatches queued to send;

## Configuration
To configure Sanatana.Notifications Sender and start monitoring events follow these guides:<br/>
-[Dependency injection](https://github.com/RodionKulin/Sanatana.Notifications/wiki/Configuration.-Dependency-injection.)<br/>
-[EventSettings](https://github.com/RodionKulin/Sanatana.Notifications/wiki/Configuration.-EventSettings.)<br/>
-[Templates](https://github.com/RodionKulin/Sanatana.Notifications/wiki/Configuration.-DispatchTemplates)<br/>

## End to end configured demo<br/>
To check out configured examples run following projects:<br/>
-Sender server that runs WCF host from console application to receive events and send dispatches.<br/>
https://github.com/RodionKulin/Sanatana.Notifications/tree/master/Sanatana.Notifications.Demo.Sender<br/>
-Client application that triggers notifications remotely from different console application.<br/>
https://github.com/RodionKulin/Sanatana.Notifications/tree/master/Sanatana.Notifications.Demo.Client<br/>