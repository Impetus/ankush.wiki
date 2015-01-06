This section covers the monitoring of running   clusters.

A very important aspect while working with clusters is monitoring its health. Ankush provides an exhaustive graphical representation and reporting system for variety of aspects.

Monitoring performance graphs at cluster level signifies collective performance of all the nodes of a cluster. Monitoring at cluster level provides the user with an extensive platform to closely monitor cluster utilization levels, Heat maps of nodes based on CPU / memory utilization, metrics based on CPU, memory, network, load and packet etc.

In a nutshell, Monitoring is all about:
* Tiles for Alerts, Warning, Services status, Node down and information
* Cluster & Node-wise System Metrics: CPU, Memory, Network, Load and Packet
* Mails for Alerts, Warning, Services status, Node down


A sample screenshot is as shown below:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image90.png)
Figure 90: Cluster Monitoring - Generic features


There are numerous generic features that are common across technologies as follows:

## **Tiles**

Tiles: The topmost item is a group of various tiles which can be an information, Warning or Alert tile. The tiles that are of Warning and Alert category are clickable while tile of information category are clickable in most of the cases.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image91.png)
Figure 91: Tiles


The significance of all the three types of tiles are as shown below.

Alert: Some critical issue(s) with the cluster that requires an immediate attention.
Warning: An issue which is not that much serious and can be ignored at this instant of time.
Information: Provides information.


The summary of generic tiles applicable to all technologies are described in Tiles Summary section. For understanding technology specific tiles, refer to “Tiles Summary” section of individual Technology specific guide.


## **Cluster Utilization**

This section provides current utilization of key system parameters at a cluster level. Cluster Utilization consists of three sections:
1.	Spark-line graph (Memory, CPU, Load and Network)
2.	Current Utilization (Memory, CPU, Load and Network in %)
3.	View All Metrics: Clicking this link opens up cluster level performance graphs for CPU, Memory, Network, Load and Packet


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image92.png)
Figure 92: Cluster Utilization


### **Monitoring Performance Graph – Cluster Level**

A sample screenshot of all metrics is as shown below. It displays the memory, CPU, load, network and packet utilization of the cluster hour-wise, day-wise, week-wise, month-wise and year-wise.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image93.png)
Figure 93: View All Metrics


## **Heat Map**

This section provides CPU and Memory utilization Heat Map of cluster nodes. Each block corresponds to a node in the cluster. The color of individual block changes independently as per the value of utilization on the corresponding node. By default CPU utilization is shown. By clicking on required metric “CPU” or “Memory” its utilization heat map can be viewed. The node IP to which that Heat Map block corresponds can be identified by resting mouse pointer on it. A tooltip will appear with IP of the node corresponding to the Heat Map.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image94.png)
Figure 94: Heat Map


Note: Refer to Legends for interpreting color coding used for Heat Map tiles.

Clicking on Heat Map of a particular node opens up node details page for that node.


## **Technology Specific Details**

This section provides details about technology specific items. In case of multiple components, a table describing list of components deployed on cluster are displayed along with their respective version. More details related to the individual components can be viewed by clicking on “>” against each component. However, the reporting system is further enhanced and provide lots of information about other components as well like Job Monitoring for a Hadoop cluster etc.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image95.png)
Figure 95: Technology Specific Details

Note: Each technology contains Cluster details page which displays Node list section through the user can further navigate to Node details page. Refer to individual sections for more details.


## **Events**

This summarizes various events occurred on the cluster. 

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image96.png)
Figure 96: Events Configuration


This table lists the events occurred on the cluster. These events includes incidents like Service Up, Service Down, Utilization changes from one range to other range etc. along with their timestamp.

## **Log**

This functionality allows user to view or download logs of a cluster.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image97.png)
Figure 97: Logs Configuration


User needs to provide inputs like log type, IP. Select the name of file to be viewed.

Type dropdown is populated with unique names of all the services / roles running over a cluster. User needs to select the service name / role which populates IP dropdown with nodes running the selected service. Next, select the node IP from IP dropdown which loads file name dropdown with all the applicable log file names available on the node. Select the log file. User can either view or download the selected log file.

Click on the “View” button to view the log which appears in the Logs section as shown below. The complete log text is not pre-fetched in one go for display. In order to enhance the performance of the application and to utilize the resources like bandwidth smartly, the logs are loaded on demand as user scrolls down.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image98.png)
Figure 98: View Logs on same page


Else, download the log file of the cluster by clicking “Download” which downloads the compressed log file in .zip format.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image99.png)
Figure 99: Download Logs

Hint: This screenshot is taken from Windows 7 machine.


## **Audit Trail**

This functionality helps to track changes in the configuration parameters of a cluster. It also helps to know the changes that are applied along with the timestamp and the user modifying it. It should be noted that the configuration changes applied on various nodes are tracked and shown separately.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image100.png)
Figure 100: Audit Trail Configuration


The details of changes in each configuration entry can be found by further opening details.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image101.png)
Figure 101: Audit Details


## **Node Utilization**

The primary level node monitoring graph includes CPU and Memory utilization graphs superimposed in the same chart which can be seen on Node Details page as shown below.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image102.png)
Figure 102: Utilization Graph of CPU/Memory


Detailed node level monitoring graphs are accessible by clicking “>” in Utilization Graph section which opens up node level performance graphs.

### **Monitoring Performance Graph – Node Level**

This includes various System Metrics graphs (i.e. CPU, Memory, Load, Network, and Packet) and other technology specific graphs organized across various relevant categories. 

Note:
1.	The technology specific graphs are covered in Node Utilization section of individual Technology specific guide.
2.	System Metrics graphs are independent of technology.

The graphs are displayed in a user-friendly tree view based categorization structure as shown below:


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image103.png)
Figure 103: Tree level graphs - Node level


The graphs are viewport context based enabled. This ensures that even the selected graphs load only when the user scrolls through it. This sets the context and enhances the performance of the application. Once the user scrolls through the graphs, each graph swiftly appears on to the screen for reference monitoring.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image104.png)
Figure 104: Utilization Metrics


All the graphs are not pre-fetched in one go for display. In order to enhance the performance of the application and to utilize the resources like bandwidth smartly, the graphs are loaded on demand as user scrolls down.

Note: How to differentiate between performance graphs at cluster and node level?

The heading of graphs at cluster level displays the cluster name while the heading of graphs or page at node level displays the IP of the node.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image105.png)
Figure 105: Performance graphs cluster / node level


**System Metrics Utilization Graph**

A sample of utilization graph for System metrics is as shown below:


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image106.png)
Figure 106: Utilization graph – System Metrics


**Process Utilization Graph **

A sample of utilization graph for Process is as shown below:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image107.png)
Figure 107: Utilization graph – Process


**Disk Utilization Graph **

A sample of utilization graph for Disk is as shown below:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image108.png)
Figure 108: Utilization graph – Disk


**CPU Utilization Graph **

A sample of utilization graph for CPU is as shown below:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image109.png)
Figure 109: Utilization graph – CPU


**Load Utilization Graph **

A sample of utilization graph for Load is as shown below:


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image110.png)
Figure 110: Utilization graph – Load


**Swap Utilization Graph **

A sample of utilization graph for Swap is as shown below:


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image111.png)
Figure 111: Utilization graph – Swap


**Memory Utilization Graph **

A sample of utilization graph for Memory is as shown below:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image112.png)
Figure 112: Utilization graph – Memory


**Network Utilization Graph **

A sample of utilization graph for Network is as shown below:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image113.png)
Figure 113: Utilization graph – Network
