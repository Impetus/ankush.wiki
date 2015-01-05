This section includes a few generic management related features using Ankush. The management functionality includes many features like adding nodes to a cluster, deleting cluster, deleting node, configuring cluster etc. This section discusses only the common cluster management options, the technology-specific options are covered in user’s guide of individual technologies.

9.1	Cluster Details

This section covers management of running (Running/Critical/Warning) clusters. Click a Cluster Tile from Cluster Overview page to view Cluster Details page as shown below.

It should be noted that throughout the documentation set, this page will be referred as Cluster Details page.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image61.png)
Figure 61: Cluster Details


The Cluster Details page can be segregated into following major information / action areas.

Information about "Tiles" are covered in Cluster Monitoring Chapter
Information about "Cluster Utilization" and Heat Maps are covered in Cluster Monitoring Chapter
"Technology Details" are covered with description of individual technologies
Information about "Management Links" and "Management Actions" are covered in Cluster Monitoring Chapter

Management Links are denoted as "Nodes >", "Configuration >" etc.
Management Actions are denoted as "Add Nodes...", "Delete Cluster..." etc.


9.2	Add Nodes

To add new nodes to a cluster, click the “Add Nodes” link from dropdown “Actions” from the top rightmost corner of the screen.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image62.png)
Figure 62: Adding Nodes


On clicking “Add Nodes”, the following view opens which mostly remains same as add node section in any cluster creation.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image63.png)
Figure 63: Add Node


Note: Add Node link is disabled if add node is already in progress.

Follow the below given steps for adding a node:
1.	Use the same steps for node retrieval using Search and Select Nodes section as done during Node Retrieval on Cluster creation page.
2.	Allocate the Roles/Services across the nodes.
3.	Click “Add”
4.	If all the field validations are passed, node addition starts. Its progress is shown on same screen as illustrated in Tracking Node Addition section.

Please note the following points for adding a node:
1.	The prerequisites for the nodes to be added is same as for nodes used for cluster crea-tion as mentioned in Prerequisites section of Working With Nodes.
2.	While add node is in progress Add button is disabled. Add node is enabled once node addition process completed.
3.	New nodes cannot be added in cluster while node addition is already in progress.


9.3	Tracking Node Addition

Node addition can be tracked along with its status through the node addition progress note that is displayed on top of the page.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image64.png)
Figure 64: Tracking Node Addition

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image65.png)
Figure 65: Node Addition Details


Cluster Overview page displays the cluster tile state as “Adding Nodes…”

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image66.png)
Figure 66: Adding Nodes… tile


Open Cluster Details page, as already discussed, by clicking on the tile. This opens up a page as shown below:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image67.png)
Figure 67: Node Addition on Cluster Details page


Click on the node addition tile to view further details of all the nodes as shown below.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image68.png)
Figure 68: Node Addition in Progress


When the nodes are successfully added, the node addition tile displays Node Addition as Completed.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image69.png)
Figure 69: Node Addition Completed


And also a node deployment success message is shown on the Add Nodes page with status as Deployment Completed.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image70.png)
Figure 70: Node Addition Success


9.4	Nodes

Clicking this link opens the Node List page as described in the following section.


9.5	Node List

This page displays the list of nodes that are part of the cluster regardless of their role. The user can perform node related operations like viewing further details, deleting nodes etc. Refer to the screenshot as shown below.

It should be noted that throughout the documentation set, this page will be referred as Node List page.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image71.png)
Figure 71: Node List


Role corresponding to individual node is represented in Type column where multiple roles on same node are separated by “/”

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image72.png)
Figure 72: Roles


This page also highlights the nodes having issues with services or utilization in a different background color.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image73.png)
Figure 73: Nodes with Issues


To view more details about individual node, click on “>” against a particular node. This opens up a Node Details view.


9.6	Node Details

Node Details page shows tile corresponding to role (service) of the node. If multiple services are configured on the node, it shown “/” separated E.g. SNN/DN/NN. It also shows all the services that are running or down on that node. It also shows the utilization graph, by default of CPU usage by hourly basis.

It should be noted that throughout the documentation set, this page will be referred as Node Details page.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image74.png)
Figure 74: Node Details


Note: This screenshot is taken from a Cassandra cluster.

The above Node Details page can be accessed through any of the two ways.

1.	On Cluster Details page, by clicking Heat Map tile corresponding to the node.
2.	On Cluster Details page, by clicking Nodes link. A Node list page is opened. Now, click “>” link corresponding to the node to open Node Details page.

Note:
If agent is down on any node then Agent down tile is shown for that node. Also, for that node, the following tiles are not displayed over UI:
•	Service status tile
•	Utilization alert/warning tile


9.6.1	Node Level Parameters

Node level parameters can be managed through Parameter management link as shown at the bottom of the page. The interface and way of adding, updating or deleting a parameter remains same at cluster and node level. Refer Parameters section for more information.

9.7	Managing & Monitoring Services - Node Level

From Node Details page, user can manage state of all the services deployed on that node.

In order to start or stop a particular service, click “Stop” or “Start” respectively against that service.

Also, all the services for a particular node can be controlled and managed through “Actions” menu at Node Details page. In order to start or stop multiple services in one go or perform a group operation, select the services to start or stop and click Actions. Start the services by clicking “Start” or stop by services by clicking “Stop”.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image75.png)
Figure 75: Managing & Monitoring Services


Note: Essentially minimum two services are deployed on each node: “Agent” and “gmond”. Other than these two, more technology specific services can be present on a node.

When a request is placed successfully, a message is displayed to the user as shown below.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image76.png)
Figure 76: Service Request Dialog


9.8	Deleting Nodes

Using “Delete Nodes” functionality user can delete nodes from a cluster by selecting nodes that needs to be eliminated.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image77.png)
Figure 77: Deleting Nodes





