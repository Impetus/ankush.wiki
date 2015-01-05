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











