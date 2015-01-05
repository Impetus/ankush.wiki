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

10.1	Tiles

Tiles: The topmost item is a group of various tiles which can be an information, Warning or Alert tile. The tiles that are of Warning and Alert category are clickable while tile of information category are clickable in most of the cases.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image91.png)
Figure 91: Tiles


The significance of all the three types of tiles are as shown below.

Alert: Some critical issue(s) with the cluster that requires an immediate attention.
Warning: An issue which is not that much serious and can be ignored at this instant of time.
Information: Provides information.


The summary of generic tiles applicable to all technologies are described in Tiles Summary section. For understanding technology specific tiles, refer to “Tiles Summary” section of individual Technology specific guide.


10.2	Cluster Utilization

This section provides current utilization of key system parameters at a cluster level. Cluster Utilization consists of three sections:
1.	Spark-line graph (Memory, CPU, Load and Network)
2.	Current Utilization (Memory, CPU, Load and Network in %)
3.	View All Metrics: Clicking this link opens up cluster level performance graphs for CPU, Memory, Network, Load and Packet


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image92.png)
Figure 92: Cluster Utilization


10.2.1	Monitoring Performance Graph – Cluster Level

A sample screenshot of all metrics is as shown below. It displays the memory, CPU, load, network and packet utilization of the cluster hour-wise, day-wise, week-wise, month-wise and year-wise.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image93.png)
Figure 93: View All Metrics


10.3	Heat Map

This section provides CPU and Memory utilization Heat Map of cluster nodes. Each block corresponds to a node in the cluster. The color of individual block changes independently as per the value of utilization on the corresponding node. By default CPU utilization is shown. By clicking on required metric “CPU” or “Memory” its utilization heat map can be viewed. The node IP to which that Heat Map block corresponds can be identified by resting mouse pointer on it. A tooltip will appear with IP of the node corresponding to the Heat Map.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image94.png)
Figure 94: Heat Map


Note: Refer to Legends for interpreting color coding used for Heat Map tiles.

Clicking on Heat Map of a particular node opens up node details page for that node.


10.4	Technology Specific Details

This section provides details about technology specific items. In case of multiple components, a table describing list of components deployed on cluster are displayed along with their respective version. More details related to the individual components can be viewed by clicking on “>” against each component. However, the reporting system is further enhanced and provide lots of information about other components as well like Job Monitoring for a Hadoop cluster etc.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image95.png)
Figure 95: Technology Specific Details



