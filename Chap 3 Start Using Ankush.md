These wiki pages enables the user to understand and use numerous features of Ankush and perform various operations. In order to effectively use Ankush some initial essential configuration settings are required to be done. The below description starts from a place when Ankush is first time deployed.

4.1	Ankush Metadata Location

Ankush creates a folder on file system to store its metadata at a location ~/.ankush (i.e. a folder with name .ankush within the home folder in which tomcat server started). Within this folder there is a folder server inside which there are multiple folders (log, repo)

Note: (~) implies user’s home directory. For root user, the home directory is /root/ and normally for any other user the home directory is /home/username/

Cleanup: If anytime user wants to perform a cleanup for fresh reinstallation of Ankush then make sure to delete this folder if manual uninstallation of Ankush is chosen as an option. In case of automatic uninstallation, the un-deployment script automatically takes care of it.

4.1.1	Repo

Within .ankush folder, there is a repo folder (~/.ankush/server/repo) which acts as a repository for Ankush. Currently the user manually needs to copy setup bundles (related to java & Oracle No SQL database) within this folder.

Note: Only after copying the required applicable bundles user can setup Oracle cluster or can specify java bundle path in Hadoop cluster setup.

4.1.2	Log

Generally in case of any trouble first point of contacts are log files. There are two files which are available for troubleshooting issues:

1. * ankush.log log file at location ~/.ankush/server/log/
2. * sshxcute.log at location ~/.ankush/server/log/


4.1.3	DB

The database connection information is stored in a file named jdbc.properties at location ~/.ankush/server/db/


4.2	Server Hosting

This section capture information related to Ankush server hosting using following two inputs:

1.	Public IP Server : Public IP or a FQDN using which the Ankush server is uniquely identifiable from external network/world
2.	Public IP Server Port: Port using which the application is reachable from external world. This is normally managed & handled by your network administrator using port forwarding at networking level.

Points to remember

* Note that regardless of location (whether in premise or external world) application must be accessible using the URL constructed from the values mentioned in Public IP Server & Public IP Server Port.

* If server hosting information changed later after already deploying clusters then status of services for clusters that are deployed before changing server hosting information is shown as down.

4.3	Browser Requirements

Ankush product is compatible with Mozilla Firefox browser (Version: 20.x – 28.x) only. Hence, this also is a pre-requisite to efficaciously use Ankush Cluster Manager.


4.4	Understanding User Interface Elements

4.4.1	Tile Level Nomenclature

The representation of tiles on Cluster Overview page follows a certain standard nomenclature as elicited below:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image1.png)
Figure 1: Tile Nomenclature


4.4.2	Page Level Actions

In Ankush UI, there is a page level action link on topmost right corner of the screen which needs to be clicked once user is done with all the data entry on page. This Action dropdown enables the user to view various technology-specific operations that can be performed within a cluster. To give an example: Add Nodes, Delete Cluster etc.

Furthermore, “Apply” and “Revert” buttons refer to saving or reverting the information entered in the form respectively. The entries are not processed and saved in the database if they are not applied.


4.4.3	Working with Grids/Tables

At places where information is represented in a certain tabular or matrix format, capabilities like searching, sorting & filtering is provided as applicable.

4.4.3.1	Search

Searching refers to finding any record(s) from the given list. Ankush intelligent searching displays the search results simultaneously as you type your alphabets.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image2.png)
Figure 2: Intelligent searching – Get as you enter


In case the search criteria does match with any value as in the available records, the search engine displays a message as “No matching records found”

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image3.png)
Figure 3: Search criteria


4.4.3.2	Sort

The availability of sorting capability on a column is showed by   symbol. Sorting refers to sort 

