
The side bar on left menu has four links in the form of icons. The purpose & description about them is as follows:


1. System Overview
2. Cluster Overview with no errors or with with errors / warnings / alerts
3. Configuration
4. User


## **System Overview**

Clicking on this opens up a page as shown below which gives overview about entire Ankush system. Each piece of key information is represented as a tile. To name a few: Nodes in use, clusters in use, users in use, cluster count per technology per environment.

It should be noted that throughout the documentation set, this page will be referred as System Overview page.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image26.png)
Figure 26: System Overview


## **Cluster Overview**

Cluster overview dashboard displays various clusters created & managed by Ankush. Each cluster is shown in the form of a tile. In running clusters, the clusters having alerts or warnings are shown separately at top to easily identify cluster with some issues. If there is error in some cluster then the icon   of cluster overview is displayed in red background  

It should be noted that throughout the documentation set, this page will be referred as Cluster Overview page.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image27.png)
Figure 27: Cluster Overview


## **Understanding Cluster Tile**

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


Number of alerts or warnings are shown in the succeeding block.

Next, CPU and memory utilization is shown pictorially.

The last block displays cluster category and the type of environment it was created in.

The next row displays any alerts or warning on the cluster with its count. Below it, average CPU & Memory utilization (for Running clusters only) is shown. The last row on any cluster tile shows the name of cluster technology like Storm, Kafka etc. followed by its environment which could be “In Premise”.

The color of border for the tile also changes along with its state & border follows the same color as used in band for showing state of cluster.


## **Cluster Tile Click Actions**

On Cluster Overview page, clicking the cluster tile, opens up different views based on state of a cluster.

### **Cluster with Running/Critical/Warning State**

Clicking on cluster tile with status as “Running” opens up a cluster details view which provides information about that cluster. This view is technology specific. In order to manage a cluster, refer to [Cluster Management](https://github.com/impetus-opensource/ankush/wiki/8-Cluster-Management) section. For more details on monitoring a cluster refer [Cluster Monitoring section](https://github.com/impetus-opensource/ankush/wiki/9-Cluster-Monitoring) section.

### **Cluster with Deploying State**

This opens up a view showing deployment progress. Refer to section Tracking Cluster Deployment Progress for more details.


### **Cluster with Deployment Error State**

Clicking on cluster tile with status as “Deployment Error” opens up a view that provides information about cluster configuration with which cluster was launched & the error that occurred in it during deployment. View of page may change based on the technology of the cluster.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image29.png)
Figure 29: Error in Cluster Deployment


For redeploying a cluster which is in Deployment Error state, refer section Redeploying Cluster with Deployment Error.


### **Cluster with Add Node State**

This opens up the same Cluster Details page as in case of Running Cluster. In order to manage a cluster, refer to Cluster Management section. For more details on monitoring a cluster refer [Cluster Monitoring section](https://github.com/impetus-opensource/ankush/wiki/9-Cluster-Monitoring) section.


### **Cluster with Removing State**

Note that when any cluster tile is in "Removing" state, the cluster tile is not clickable.


## **Creating New Cluster**

In order to create a new cluster, the user needs to click on a tile with “+”. On clicking it, a dialog is displayed as shown below. This dialog shown a list of technologies as supported by Ankush. To create a new cluster user need to select the cluster technology through this dialog. The steps specific to the individual cluster technology is covered in detail in [Cluster Creation section](https://github.com/impetus-opensource/ankush/wiki/7-Cluster-Creation) section.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image30.png)
Figure 30: Select Technology


## **Configuration**

Clicking on configuration link, opens up the same page with which user has already interacted during the application setup.


## **User**

Click User icon to open a user panel. In the opened panel, user can view the name of the logged in user followed by two links as change password and sign out. This feature is accessible anytime regardless of the level of nesting in hierarchy in main view.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image31.png)
Figure 31: User panel


### **Changing Password**

Enter required details. Enter new password. Next, click the “Apply” button.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image32.png)
Figure 32: Change Password
