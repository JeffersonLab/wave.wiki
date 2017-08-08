# Overview
The WAVE application is a client-server web application and utilizes multiple web services to provide data.  The myget web service is queried to obtain MYA archive data.  The epics2web web service is queried to obtain live EPICS data.  The application itself is serviced by the WAVE server.

# Client Side (Web Browser)
The client side JavaScript code is organized into classes.   The following UML class diagram shows the class relationships:


![Alt text](https://g.gravizo.com/source/svg?https%3A%2F%2Fraw.githubusercontent.com%2FJeffersonLab%2Fwave%2Fmaster%2Fdoc%2Fclient.umlgraph)

Diagram is written in UMLGraph syntax so that it can be easily updated by anyone.  It can be edited [here](https://github.com/JeffersonLab/wave/blob/master/doc/client.umlgraph).  Diagram is generated dynamically by web service [here](http://www.gravizo.com/).  More information about UMLGraph can be found [here](https://www.spinellis.gr/umlgraph).

# Server Side (Web Services / Server)

[epics2web](https://github.com/JeffersonLab/epics2web)