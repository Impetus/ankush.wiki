## **Redeploying Cluster with Deployment Error**

This feature enables user to redeploy a cluster by making necessary changes or applying fixes. This feature ensures that the failed cluster deployment settings and entries can be reused by making the necessary changes only. Click on a cluster which is in Deployment Error state and needs to be redeployed.

As soon as the user clicks on Deploy button, the deployment process is initiated provided all the fields pass the validations and no errors are occurred. The user is automatically directed to Cluster Overview page where a new cluster tile is shown with state as “Deploying”. Suppose, an error is occurred while deploying a cluster. Then, the cluster tile turns Red with state as “Deployment Error”.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image57.png)
Figure 57: Cluster with Deployment Error State


Click on the tile with state as “Deployment Error”, the deployment progress report is shown along with error highlighted in Red.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image58.png)
Figure 58: Cluster Deployment Error Details


As already explained, Ankush strives to make your user experience better. Ankush provides a functionality of redeploying the cluster by resolving only the errors simultaneously reusing the data already entered throughout the cluster creation process. Hence, just navigate in to the Setup Details page through Setup Details link. The errors are highlighted in Red. All the required fields are editable on this page with a redeploy option at your disposal.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image59.png)
Figure 59: Editing Fields of a Failed Cluster


Also, check out the Node Details page through Node Details link. This displays a list of all nodes along with their status.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image60.png)
Figure 60: List of Nodes with Status


Note: Redeployment of a Hadoop cluster is not supported currently.
