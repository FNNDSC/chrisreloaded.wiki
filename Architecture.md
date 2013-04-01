Some diagrams regarding the architecture of ChRIS.


# System Overview
ChRIS consists of a web-frontend which interacts with a backend. The backend itself controls the database, filesystem, the DICOM listener and the Cluster. In addition to the web-frontend, ChRIS can be controller via an API.

![System Overview](http://fnndsc.github.com/chrisdiagrams/overview.new.png)
 
 
 
# Launch Pipeline
Processing can be launched either through the web-frontend or by using the terminal. In both cases, the ***launcher.php*** ties together the execution code and the ChRIS activity feed by managing feed creation and status. 

![Launch Pipeline](http://fnndsc.github.com/chrisdiagrams/launcher.png)



# Model-View-Controller Layout
The ChRIS was designed after the Model-View-Controller pattern. User interface related code sits in the ***view/*** folder, object representations (entities) are located in ***model/*** and all logical code resides in ***controller/***.
![Model-View-Controller](http://fnndsc.github.com/chrisdiagrams/mvc.png)