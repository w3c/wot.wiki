
# Architecture model

## Mode of use

We were looking for a tool to exchange the representations of the architecture model in a editable way which in the best case also allows for change tracking. Github wiki and [Gravizo](http://www.gravizo.com) in combination with [PlantUML](plantuml.sourceforge.net/) by means of the editor [Planttext](http://www.planttext.com/planttext) seem to do the job. 

Note: Some times the code syntax contains chars (e.g., new lines) that the processor isn't able to sent to Gravizo properly, when this happen you can use a converter ([http://www.gravizo.com/#converter](http://www.gravizo.com/#converter)). Use the result as url in your image tag.

## Architecture sketch


![Architecture sketch](http://g.gravizo.com/g?
@startuml;
component [WoT Servient];
package "The classic Web" {;
[Web Browser] -> [WoT Servient] ;
[Web Server] <- [WoT Servient] ;
};
[other \n WoT Servient] <-up-> [WoT Servient];
package "Mapping to Physical Device" {;
  [WoT Servient] <-down-> [WoT Servient \n for physical device];
  [WoT Servient \n for physical device] - [Sensor/Actor Device];
};
note right of [WoT Servient];
  WoT Servients run applications that expose or consume ;
  "Things" through an API and Protocol bindings ;
end note;
@enduml
)

*[DP] Feel free to comment on each sketch*



## Real Things accessible via Servients in the Web

### Principle Model

![Virtual Instance](http://g.gravizo.com/g?
@startuml;
package "Virtual Instance" {;
Servient -down- [Event Sources] ;
Servient -down- [Recources] ;
Servient -down- [Actions];
};
package "Real Thing" {;
Mech_El_IF -down- [Sensors];
Mech_El_IF -down- [State];
Mech_El_IF -down- [Actors];
};
Sensors -up..> [Event Sources] : sensing;
[Actions] ..> Actors;
@enduml
)

#### Assumptions on Virtual Instance:
* Virtual Instance has actions, resources, and event sources.
* Actions, resources, and event sources contain APIs of a thing and code that how to actuate or sense a thing including protocol binding.
* A Virtual Instance ties to a real thing.
* More than one Virtual Instances can be allocated to a WoT Servient.
* Virtual Instance is instantiated by WoT Servient from script or code (i.e. Device Driver).

### Real Implementations for legacy devices (e.g. a bluetooth lock)


![RealBT](http://g.gravizo.com/g?
@startuml;
package "Virtual Lock Instance BT" {;
LockServientBT - [Locking Event BT] ;
LockServientBT - [Lock Position, Lock Usage BT] ;
LockServientBT - [Lock Control BT];
};
package "BT GW" {;
BT_V -up- [BT Adapter];
};
package "BTLock" {;
LockIFM - [Lock Position Sensor BT];
LockIFM - [Lock State BT];
LockIFM - [Locking Motor BT];
BT_L - [LockController];
LockController - [Locking Motor BT];
LockController - [Lock Position Sensor BT];
};
BT_L -up..> BT_V;
[Lock Control BT] ..> [BT Adapter];
[BT Adapter] ..> [Locking Event BT];
@enduml
)



## How are things accessible from todays web

### Client Side Scripting
![ClientSideScripting](http://g.gravizo.com/g?
<img src='http://g.gravizo.com/g?
@startuml;
package "Browser \n Web Client" {;
[Browser Engine] -down- Client;
[Browser Engine] -right- %28%29 ScriptAPI;
[Client Side Script] -left- %28%29 ScriptAPI;
};
package "Virtual Instance" {;
Servient -down- [Event Sources] ;
Servient -down- [Resources] ;
Servient -down- [Actions];
};
Client -down.. Servient;
package "Real Thing" {;
Mech_El_IF -down- [Sensors];
Mech_El_IF -down- [State];
Mech_El_IF -down- [Actors];
};
Sensors -up..> [Event Sources] : sensing;
[Actions] ..> Actors : actuation;
@enduml
'>
)


### Servient Side Scripting 

![ServientSideScripting](http://g.gravizo.com/g?
<img src='http://g.gravizo.com/g?
@startuml;
package "Web Server" {;
[Server Engine] -down- HTTPEndpoint;
};
package "Virtual Instance" {;
Servient -down- [Event Sources] ;
Servient -down- [Resources] ;
Servient -down- [Actions];
Servient -right- %28%29 ScriptAPI;
[Servient Side Script] -left- %28%29 ScriptAPI;
};
HTTPEndpoint -down.. Servient;
package "Real Thing" {;
Mech_El_IF -down- [Sensors];
Mech_El_IF -down- [State];
Mech_El_IF -down- [Actors];
};
Sensors -up..> [Event Sources] : sensing;
[Actions] ..> Actors : actuation;
@enduml
'>
)

## Real Things interacting via the Web

![RealB](http://g.gravizo.com/g?
@startuml;
box "Virtual Instance A" %23LightBlue;
entity EventSourceA1;
entity ResourcesA;
entity ActionA1;
boundary ServientA;
end box;
box "Virtual Instance B" %23LightGreen;
boundary ServientB;
entity EventSourceB1;
entity ResourcesB;
entity ActionB1;
end box;
ServientB --> ServientA : Subscribe_EventA;
EventSourceA1 --> ServientA : EventA;
EventSourceA1 --> ResourcesA : EventA;
ServientA --> ServientB : EventA;
ServientB --> ActionB1 : TriggerB1;
EventSourceB1 --> ResourcesB : SensedActionB1;
@enduml
)


Needs further work:
* All events, actions are mirrored as resource
* To support late binding use pub/sub
* Subscribe_EventA of B is not necessarily sent by B
* Also enables proxies due to resource constraints of servients
* Instance/logic binding events to actions
* Example: Mapping to conrete protocol



***

# Demos how to use PlantUML

Please take a look at the code by editing the page.

### Graphs

![Alt text](http://g.gravizo.com/g?
  digraph Gdir {
    aize ="4,4";
    main [shape=box];
    main -> parse [weight=8];
    parse -> execute;
    main -> init [style=dotted];
    main -> cleanup;
    execute -> { make_string; printf}
    init -> make_string;
    edge [color=red];
    main -> printf [style=bold,label="100 times"];
    make_string [label="make a string"];
    node [shape=box,style=filled,color=".7 .3 1.0"];
    execute -> compare;
  }
)

### UML


![Alt text](http://g.gravizo.com/g?
@startuml;
actor User;
participant "First Class" as A;
participant "Second Class" as B;
participant "Last Class" as C;
User -> A: DoWork;
activate A;
A -> B: Create Request;
activate B;
B -> C: DoWork;
activate C;
C --> B: WorkDone;
destroy C;
B --> A: Request Created;
deactivate B;
A --> User: Done;
deactivate A;
@enduml
)

