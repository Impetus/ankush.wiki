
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
