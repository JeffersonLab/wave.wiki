# Overview
The WAVE application is a client-server web application and utilizes multiple web services to provide data.  The myget web service is queried to obtain MYA archive data.  The epics2web web service is queried to obtain live EPICS data.  The application itself is serviced by the WAVE server.

# Client Side (Web Browser)
The client side JavaScript code is organized into classes.   The following diagram shows the class relationships:


![Alt text](https://g.gravizo.com/svg?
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


![Alt text](https://g.gravizo.com/source/svg?/**
 *
 */
class Viewer
class ArchiveViewer extends Viewer {}
)    

[How to Edit Diagram](https://github.com/TLmaK0/gravizo)   
[More UMLGraph Info](https://www.spinellis.gr/umlgraph)

# Server Side (Web Services / Server)

[epics2web](https://github.com/JeffersonLab/epics2web)