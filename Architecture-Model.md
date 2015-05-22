# Architecture model

Note: Some times the code inside DOT syntax contains chars (e.g., new lines) that the processor isn't able to sent to Gravizo, when this happen you can use this converter to transform to Gravizo url and from Gravizo url to DOT syntax. Use the result as url in your image tag (Converter can be found on http://www.gravizo.com/).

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



Use of PlantUML in Wiki...

![Alt text](http://g.gravizo.com/g?
  digraph G {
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