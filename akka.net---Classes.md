
***
https://getakka.net/api/index.html

***
### Class Backoff​Supervisor
Actor used to supervise actors with ability to restart them after back-off timeout occurred. It's designed for cases when i.e. persistent actor stops due to journal unavailability or failure. **In this case it is better to wait before restart**.
```
Props supervisor = BackoffSupervisor.Props(backoffOptions);
IActorRef actorRef = Sys.ActorOf(supervisor, "echoSupervisor");
```
***
### Class Echo​Actor
An Echo​Actor is an actor that echoes whatever is sent to it, to the TestKit's Test​Actor. 
By default it also echoes back to the sender, unless the sender is the Test​Actor 
(in this case the Test​Actor will only receive one message).
***
### Class Props
This class represents a configuration object used in creating an Actor​Base. 
It is immutable and thus thread-safe.
```
Props childProps = Props.Create<EchoActor>();
```
***
### Class Backoff
Builds back-off options for creating a back-off supervisor. 
You can pass Backoff​Options to Props(Backoff​Options).
```
 BackoffOptions backoffOptions = Backoff.OnStop(childProps, "myEcho",
                TimeSpan.FromSeconds(3),
                TimeSpan.FromSeconds(30),
                randomFactor: 0.2);
```
***
