# Overview
The WAVE application is a client-server web application and utilizes multiple web services to provide data.  The myget web service is queried to obtain MYA archive data.  The epics2web web service is queried to obtain live EPICS data.  The application itself is serviced by the WAVE server.

# Client Side (Web Browser)
The client side JavaScript code is organized into classes.   The following diagram shows the class relationships:


![Alt text](https://g.gravizo.com/source/svg/custom_marker1?https%3A%2F%2Fraw.githubusercontent.com%2FJeffersonLab%2Fwave%2Fmaster%2FREADME.md)
<details> 
<summary></summary>
custom_mark1
class Viewer
class ArchiveViewer extends Viewer {}
custom_mark1
</details>

[How to Edit Diagram](https://github.com/TLmaK0/gravizo)   
[More UMLGraph Info](https://www.spinellis.gr/umlgraph)

# Server Side (Web Services / Server)

[epics2web](https://github.com/JeffersonLab/epics2web)