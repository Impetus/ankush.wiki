These wiki pages enables the user to understand and use numerous features of Ankush and perform various operations. In order to effectively use Ankush some initial essential configuration settings are required to be done. The below description starts from a place when Ankush is first time deployed.

4.1	Ankush Metadata Location

Ankush creates a folder on file system to store its metadata at a location ~/.ankush (i.e. a folder with name .ankush within the home folder in which tomcat server started). Within this folder there is a folder server inside which there are multiple folders (log, repo)

Note: (~) implies user’s home directory. For root user, the home directory is /root/ and normally for any other user the home directory is /home/username/

Cleanup: If anytime user wants to perform a cleanup for fresh reinstallation of Ankush then make sure to delete this folder if manual uninstallation of Ankush is chosen as an option. In case of automatic uninstallation, the un-deployment script automatically takes care of it.
