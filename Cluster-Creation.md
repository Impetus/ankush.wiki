A new cluster creation process can be initiated by clicking “+” tile from Cluster Overview page. Refer to Creating New Cluster for more details.

Clicking “+” tile opens a dialog for selecting the required technology. Select the technology for which user needs to create a cluster for. After clicking technology tile, a new second level page is opened which has various common inputs as detailed below. For e.g. if a user clicks on Cassandra technology tile in “Technology Stack” dialog, then the following screen opens up.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image33.png)
Figure 33: Creating Cluster


## **General Details**

General details section covers basic information about a cluster including cluster name and description.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image34.png)
Figure 34: General Details

Description input is available with few technology clusters only.


## **Java**

Java section covers Java related preferences.

User is provided with two options:
Install Java: Ankush can be used to install Java on all the machines be checking Oracle Java JDK field and specifying the name of Java Setup Bundle (64 bit bundles supported formats are: .bin, .zip and .tar.gz). The specified Java setup bundle must be present in Ankush Repo as specified in Repo section.

Use existing Java: If Java already exists on all the machines, then skip the above step and directly specify the Java Home path.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image35.png)
Figure 35: Java


•	If java installation is requested then java must not be installed on any node in the clus-ter.
•	If Java installation not requested rather JAVA_HOME path is specified then across all the nodes of cluster same vendor + version of java must be installed & the JA-VA_HOME location must also be same across all nodes.

## **Working with Nodes**

A cluster is made up of nodes. Hence, node selection for creating a cluster is a common action across all the clusters & is an essential part of any cluster creation. In this section of the Getting Started Guide, a basic part which is common across technologies particularly for node authentication and retrieval is covered. Specific fields related to a particular Technology which are displayed in the node list section post node retrieval are discussed in the individual technology-specific guides.

In order to create a cluster, user needs to provide following information related to nodes. It has to be done in the following predefined sequence:

1.	Provide Node Authentication information
2.	Retrieve Nodes
3.	Inspect Nodes: This activity is optional. Refer Nodes Inspection section for more information. This functionality can be used to confirm whether the below mentioned prerequisites like Firewall, Require TTY, Sudo user, Loopback address, Wget existence etc. are fulfilled or not.

### **Hardware Recommendations**

Processor - Dual Core
RAM - 2GB (Minimum)


### **Supported Environments**

The list of environments that are supported for nodes of a cluster are as follows:

**Supported Versions**
OS - Ubuntu Server 64 bit  (12.04), CentOS Server 64 bit  (6.2, 6.3, 6.4)
Java (64 bit) - Java 6 (OpenJava, Oracle Java), Java 7 (OpenJava, Oracle Java)

Note: Although, Ankush supported Java 6 and Java 7 both for the cluster nodes, but the user may need to consider the Java version prerequisites pertaining to individual technology. For e.g. Cassandra 2.x versions necessarily requires Java 7 version on cluster nodes. It does not work with Java 6.

### **Software Prerequisites**

In order to create big data clusters using Ankush, the user must ensure that the following prerequisites are fulfilled on all the nodes.

•	All nodes should have a user account that has common credentials for login across all the nodes
•	/etc/hosts file should contain the proper IP Address & host-name mapping for all the nodes that are part of the cluster. The node loopback IP (e.g. 127.0.0.1) should be disabled on all the nodes
•	Following software should be installed on all the nodes used for cluster creation:
o	wget
o	zip
o	unzip
o	tar
o	ssh server and client
o	apt-get (for Ubuntu)
o	yum (for CentOS)
o	Java (Optional)

•	Enable NTP on cluster and Ankush server host
The clock must be synchronized between all the nodes in a cluster and machine that runs Ankush server. NTP refers to Network Time Protocol that helps in synchronizing time between all the machines. It is mandatory for Oracle, HBase

•	Disable iptables/firewalls
Iptables must be disabled on each host of a cluster to make them reachable through Ankush. This can be done by running following command on each host:

CentOS	service iptables save
service iptables stop
chkconfig iptables off
Ubuntu	ufw disable

•	Ensure that the /sbin path is included in path variable

•	Configure /etc/hosts
/etc/hosts file must be configured for Ankush to function smoothly. Ensure that the user performs the following configuration on all the hosts as well as on Ankush server machine:

1.	All loop back entries must be removed/commented

Default view:
127.0.x.x 
::1

Commented view:
#127.0.x.x 
#::1

2.	Must have proper binding of host with IP

IP	hostname	localhost
e.g. 192.168.XXX.XXX	FQDN	localhost

•	Check RequiresTTY
Default “Requirestty” must be disabled for Ankush to function. To disable tty, comment or delete the following line in /etc/sudoers on each host in the cluster:

default requirestty

•	Configure /etc/sudoers
Make sure that “User” with which cluster deployment is to be done is a pseudo-user or user having administrator privileges. This can be done by having following entry in /etc/sudoers file on each host:

<username>	ALL=(ALL)	ALL


•	Configure NOPASSWD in /etc/sudoers
If you are using shared key authentication in case of in premise machines then make sure to configure NOPASSWD setting for the user.

Note: A private key file (e.g. id_rsa) whose corresponding public key file (e.g. id_rsa.pub) is copied to authorized_keys to all the nodes used in the cluster to allow passowrdless ssh.

username    ALL=(ALL) NOPASSWD: ALL

Use the following code to configure your system in such a way that you need not to enter your password while executing admin/sudo operations.

Tip: Make your work easy by configuring your system in such a way that need not to enter password every time to engage in admin/sudo activities. Use “username ALL=(ALL) NOPASSWD:ALL” code just below the "%sudo   ALL=(ALL:ALL) ALL" line. In case, this code is not placed appropriately as recommended, then "%sudo ALL=(ALL:ALL) ALL" entry will override your configuration.

•	Install psmisc rpm
Download rpm from the given link:
ftp://ftp.muug.mb.ca/mirror/centos/6.5/updates/x86_64/Packages/psmisc-22.6-19.el6_5.x86_64.rpm 

Command for downloading:
wget ftp://ftp.muug.mb.ca/mirror/centos/6.5/updates/x86_64/Packages/psmisc-22.6-19.el6_5.x86_64.rpm

Command for installing:
rpm –Uvh psmisc-22.6-19.el6_5.x86_64.rpm


•	Configure repositories (CentOS only)

Ankush installs few software from EPEL repositories which are not a part of default CentOS installation. Therefore, for CentOS systems make sure to have EPEL latest version installed on your hosts. This can be checked by running the following commands:

1.	To install epel & atomic repository:

wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm

sudo rpm -Uvh epel-release-6*.rpm

2.	Confirm repo list for epel

yum repolist

Output of above command should have EPEL and atomic mentioned in the repo list.

repo id repo name                                                 status
base            CentOS-6 - Base                                           6,381
epel            Extra Packages for Enterprise Linux 6 - x86_64            8,626
atomic       CentOS / Red Hat Enterprise Linux 6 - atomicrockettur   946
extras CentOS-6 - Extras                                         12
rpmforge        RHEL 6 - RPMforge.net - dag                               4,594
updates         CentOS-6 - Updates                                          562
virtualbox      Oracle Linux / RHEL / CentOS-6 / x86_64 - VirtualBox         19
repolist: 20,194


### **Node Authentication**

“Node Authentication” section on cluster creation page captures input related to user name & authentication. This is the information related to common user login account that must exist on each node which user wants to apply to the cluster. The three kind of inputs captured are as follows:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image36.png)
Figure 36: Node Authentication


•	Username: Enter the user name that will be used for login (This must be same across all the nodes as per also mentioned in prerequisites.)
•	Authentication Type: A user account can be authenticated either using password or using the second option of shared key. Depending on the type of authentica-tion selected, the next input changes either to “Password” or to “File Upload” to upload the shared key
•	Password / File Upload: 
o	Password: If in above input the selected authentication type is password then the user needs to enter password. (See image given above for password)

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image37.png)
Figure 37: Authentication: Password


o	File Upload: If the authentication type selected above is “Shared Key”, then clicking on this input opens up a file upload dialog where user needs to up-load the shared key. (See image given below for shared key)

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image38.png)
Figure 38: Authentication: Shared Key


### **Node Retrieval**

There are two main sections of inputs for node selection namely:

•	Search and Select Nodes: This captures information for node selection criteria
•	Node List: This shows the retrieved / detected nodes. The output may vary as per the technology. However, few items or columns remains same regardless of the technology.
Note: Node retrieval is applicable for in-premise environment clusters only.

Search and Select Nodes

This section takes three inputs from the user:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image39.png)
Figure 39: Search & Select Nodes


•	Mode: Captures the method of specifying node information which could be IP Range or File Upload
o	IP Range: Provide a node detection pattern in the input “IP Range” as shown below:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image40.png)
Figure 40: Search Nodes: IP Range


o	File Upload: In this case the next input changes to File Upload. The user needs to upload a file that contains information related to nodes. Each line of the uploaded file can consist of valid IP address or node detection patterns.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image41.png)
Figure 41: Search Nodes: File Upload


**Node Detection Patterns**

User can specify various patterns for node detection. A detailed information about the patterns are as follows:

Range:
It could be in any octant not necessarily last one only - 192.168.41.90-93
Open Range upper bound unspecified:
Default upper bound taken as 255 when not specified - 192.168.41.134-
Open Range lower bound unspecified:
Default lower bound taken as 0 when not specified - 192.168.41.-5
CIDR Notation: /xx - 192.168.41.xyz/28    192.168.41.0/28
Multiple values per octant:
Separated by comma(,) - 192.168.41,43.0/28
Multiple patterns can also be specified which could be any combination from above - 192.168.3-5,7.1/6   192.168.41,43


**Points to remember**
1.	Multiple patterns needs to be separated by space and not by comma as comma is reserved for separating multiple values in an octant.
2.	Each octant can have values from 0 – 255 (actually 1-254 in relevant octants as IP addresses ending with 0 & 255 are reserved for special purpose like network iden-tification & broadcasting).
3.	The range should always in format of lowerLimit – upperLimit
4.	While using file upload for specifying nodes, the individual node IP or pattern should be separated by newline or space
5.	If no value specified after comma (,) then value 0 is taken by default for next un-specified value.

•	Rack Mapping: This feature helps in classifying nodes rack-wise. This is not a mandatory input.

Note: Rack mapping is supported with few technologies only.

o	Upload File: Upload the rack mapping file. It’s format is to be saved in a text file as:
IP1:DataCenter1:RackX
IP2:DataCenter2:RackY
IP3:DataCenter3:RackA
IP4:DataCenter4:RackB

After clicking “Retrieve” button, its caption changes to “Retrieving” & then node list is populated with nodes matching the given node selection criteria.

Common part from this node list as follows:

In this grid first, second & last column remains same across all technologies. The node filters & search box also remains same.

In this retrieved node list, the nodes which are not available for selection are highlighted with different background color & the checkbox for node selection in those rows are disabled.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image42.png)
Figure 42: Node List

On clicking “>” opens up a page that provides more details about the information relate to that node.


Possible reason for disabling the checkbox & highlighting the node as unavaila-ble are:
•	Node unavailable (not online)
•	Node authentication failure
•	Node already in use in some of the existing cluster
The below figure shows a sample screenshot of node details where node is available for use.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image43.png)
Figure 43: Node Availability Details1

The below figure shows a sample screenshot of node details where node is available for use but it is not authenticated. Hence, it cannot be used.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image44.png)
Figure 44: Node Availability Details2


The below figure shows a sample screenshot of node details where node is already in use. Hence, it cannot be used.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image45.png)
Figure 45: Node Availability Details3


The below figure shows a sample screenshot of node details where node is not reachable. Hence, it cannot be used.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image46.png)
Figure 46: Node Availability Details4



### **Node Inspection**

This feature enables the user to inspect nodes prior to cluster deployment. This increases the possibility of cluster being deployed in a good health without any error, alert or warning. It checks for a lot parameters and probable places where an error might occur.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image47.png)
Figure 47: Inspect Nodes


The various parameters that it checks for are as follows:

1.	Connection Status
2.	AnkushAgent service running
3.	AnkushAgent directory existence
4.	Firewall
5.	Port availability
6.	Require TTY
7.	Sudo user
8.	Loopback address
9.	Wget existence
10.	JPS process list
11.	Overall Status

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image48.png)
Figure 48: Node Inspection


## **Configuring Vendor & Version**

The common fields in configuration across all components are as follows:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image49.png)
Figure 49: Common Configuration


1.	Component vendor
2.	Component version
3.	Component Setup Bundle source: The possible sources are-
a.	Download:
•	Source URL /Path: If bundle source is Download then download URL is to be provided.
Note: If download option is selected for downloading component setup bundle then the download URL must be accessible from nodes where it is supposed to be installed. Secondly there should not be any restriction on download limit which might hinder in bundle downloading.
b.	Local:
•	If local path is provided for setup bundle of specified technology, then the com-ponent setup bundle must be available in the local file system of each node where this component needs to be installed. Also, there must be access (read) permissions to that bundle location.
•	The component Setup bundle path provided must be absolute path to the bun-dle
4.	Installation Path: In this input user needs to specify the place on local file system where user wants to install this component. User must have sufficient read/write access to the specified location.

## **Configuring Technology Specific Details**

### **Technology Configuration**

In order to find more details about the technology specific configuration parameters, refer to specific technology guides.

### **Default Values for Configuration**

The configuration parameter inputs are prepopulated with default values that are recommended as per best practices. The default values also helps to minimize the number of inputs for quickly deploying a cluster.

### **Node Specific Configuration**

In the retrieved nodes, there could be node’s specific configuration applicable to technology like as shown below for Oracle technology.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image50.png)
Figure 50: Node Specific Configuration


Note: In many of the path related configuration parameters, the default value that appears contains “$user”. It should be noted that, it automatically gets updated to “username” based on the value provided in user name input of node authentication.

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
