## **Deploying Cluster**

•	In the retrieved nodes, allocate the Roles/Services across the nodes. The names of Roles and services displayed against nodes will change according to technology. The user needs to select roles applicable for the technology for which a cluster is deployed.
•	Ensure that inputs specific to the cluster technology are entered completely as per your configuration requirements.
•	For increasing the chances of successful deployment of any cluster, Ankush team recommends to use “Inspect Nodes” feature as mentioned in Inspect Nodes section.
•	Click “Deploy” button located at rightmost top of the main cluster creation screen.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image51.png)
Figure 51: Click Deploy


•	Rectify errors, if any. The description of the errors is shown on top of the page as well as the erroneous fields are highlighted in Red color.
•	Next, the cluster creation page is automatically closed and user is redirected to main Cluster Overview page wherein user can view the cluster is Deploying state. Tap on to the cluster to view its deployment progress.


**Validations**

Every field on any page is validated through certain criteria for entering values into it. This enables to maintain a certain standard format of data as required. When that criteria is not met, error messages are displayed as shown below:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image52.png)
Figure 52: Validation - Error messages


Furthermore, the error links are clickable. On clicking it, it shifts the focus of cursor to the exact error field in which inputs are required in order to successfully complete a transaction. It should be noted that in certain cases where the validation value is not an input field but shown as a table cell then the error description link would not transfer its focus to the erroneous field.


## **Tracking Cluster Deployment Progress**

After completing necessary information for cluster creation, user can proceed for cluster deployment by clicking the “Deploy” button. If there is any validation error in inputs then error is highlighted & is shown on top of the page. If there is no validation error then the page is closed and the view is automatically switched to “Cluster Overview“.

In cluster overview page, user can now see a new cluster tile with its state as “Deploying”. If some error occurs during cluster deployment then the state-name of that tile changes to “Deployment Error” along with color coding of tile. Details related to deployment error can also be identified by clicking on that tile. Quickly Redeploy your cluster by using Redeploy functionality. Refer to “Redeploying Cluster with Deployment Error” section for more details.

To monitor the progress of cluster under deployment, user needs to click on the cluster tile with status “Deploying…” which opens up a page using which cluster creation progress can be monitored.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image53.png)
Figure 53: Deployment Progress


The opened up page shows three items. By default Deployment progress is visible on page.

•	Setup Details: This link opens up a detailed view that shows the configuration that was provided for cluster creation. It should be noted that the fields are not editable in this case as the cluster is getting deployed as shown below.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image54.png)
Figure 54: Setup details


•	Node Status: This allows user to have a look at setup progress on all the nodes at the same time.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image55.png)
Figure 55: Node status


On further drilling down by clicking on the “>” icon as shown on the rightmost column of Node List, user can view node-wise detailed progress chart that covers current ongo-ing activities as well as actions already performed on that node.

•	Deployment Progress: This section shows high-level overall progress of cluster creation

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image56.png)
Figure 56: Deployment in Progress


The progress layout (“Deployment Progress”) remains same across multiple cluster technologies. However, the exact detailed contents of this page or its sub-section/sub-pages may vary depending on the cluster technology.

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
