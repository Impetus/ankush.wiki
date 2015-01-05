
The side bar on left menu has four links in the form of icons. The purpose & description about them is as follows:


1. System Overview
2. Cluster Overview with no errors or with with errors / warnings / alerts
3. Configuration
4. User


7.1	System Overview

Clicking on this opens up a page as shown below which gives overview about entire Ankush system. Each piece of key information is represented as a tile. To name a few: Nodes in use, clusters in use, users in use, cluster count per technology per environment.

It should be noted that throughout the documentation set, this page will be referred as System Overview page.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image26.png)
Figure 26: System Overview


7.2	Cluster Overview

Cluster overview dashboard displays various clusters created & managed by Ankush. Each cluster is shown in the form of a tile. In running clusters, the clusters having alerts or warnings are shown separately at top to easily identify cluster with some issues. If there is error in some cluster then the icon   of cluster overview is displayed in red background  

It should be noted that throughout the documentation set, this page will be referred as Cluster Overview page.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image27.png)
Figure 27: Cluster Overview


7.3	Understanding Cluster Tile

Let us understand a cluster tile by viewing a sample tile as shown below.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image28.png)
Figure 28: Understanding Cluster Tile


A name shown at the topmost on any cluster tile is name of the cluster.
The row below it specifies its state. State name is displayed in a band having a specific background color pertaining to its state. On similar lines, the border of the tile is also highlighted in the same color. The various states are Running, Deploying…, Critical, Removing & Deployment Error.

Deploying - When the Cluster / Store is being set up
Deployment Error- If there is an error during Cluster Set up
Running - When the Cluster is working well with utilization below Warning levels
Critical - When there is a Critical error / issue with two possible reasons:
a.	Any node of Cluster is working with utilization above Alert levels
b.	Any service is down
Warning - When the Cluster is performing above the Warning level but below the Alert levels
Adding Nodes - When a node is being added in the cluster
Removing Nodes - When a node is being removed from the cluster
Removing - When the cluster is getting removed


