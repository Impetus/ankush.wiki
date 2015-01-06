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
