
# Architecture model

## Mode of use

We were looking for a tool to exchange the representations in a editable way which in the best case also allows for change tracking. Github wiki and Gravizo in combination with plantUML seem to offer what we were looking for. 

Note: Some times the code inside DOT syntax contains chars (e.g., new lines) that the processor isn't able to sent to Gravizo properly, when this happen you can use a converter (http://www.gravizo.com/#converter). Use the result as url in your image tag.

## Architecture sketch


![Alt text](http://g.gravizo.com/g?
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



# Demos how to use PlantUML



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

