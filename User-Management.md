
## **User Management**

User management module enables the user to add, update credentials / details or delete a user.

### **Add User**

“Admin Account” section allows the user to add users. By default, an admin user already exists. Click the Add button to add details for a new user. Four attributes related to a user namely First Name, Last Name, User ID & Email are captured. Enter the required details. An auto-generated Password is mailed to the user on the given email ID. Click the Add button multiple times for creating more users.

Note: In order to make the aforesaid fields’ editable, click on the currently set value, it automatically converts into an editable field.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image13.png)
Figure 13: Add user


### **Update User Details**

“Admin Account” section allows the user to update user details like first name, last name and Email id which is used for communication. In order to make the aforesaid fields’ editable, click on the currently set value, it automatically converts into an editable field as shown below.

Note: User id cannot be changed.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image14.png)
Figure 14: Update User Details


### **Enable/Disable User**

Ankush allows the access control to the application by offering support for enabling or disabling user accounts. By default, the newly created account status is “Enabled”. To disable the account anytime, select Account Status as “Disabled” for corresponding user.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image15.png)
Figure 15: Enable/Disable User


A disabled user will view the following message on the login screen after a login attempt.

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image16.png)
Figure 16: Disabled Account


### **Delete User**

“Admin Account” section allows the user to delete users. Click   to delete the user. A notification mail is sent to the user with the subject “Your Ankush Account has been deleted”

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image17.png)
Figure 17: Delete user confirmation


### **Email Account**

The “Email Account” section allows the user to configure email account settings. By default, the Email Server Port and other details are prepopulated in this section, update the details as required.

1.	Email Server: IP or host name of email server
2.	Email Server Port: Port on which SMTP service is accessible for sending mail
3.	Email: A valid user account information that is used to send mail (in format like abc@pqr.xyz)
4.	Account Password: Password for above mentioned Email account
5.	Confirm the password by retyping the same
6.	Use SSL: If the mail server expects connection on SSL then user needs to check it.


![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image18.png)
Figure 18: Configure Email Account

The mail client is authenticated with server (#1) for sending mail using above mail id (#3) & password (#4). For mail functionality to work properly the mentioned server (#1) must have valid working account present on it for sending mail. Also ensure that mail server & port is properly accessible from the Ankush server.


## **Server Hosting**

This section capture information related to Ankush server hosting using the following inputs:

![] (https://raw.githubusercontent.com/wiki/impetus-opensource/ankush/images/Image19.png)
Figure 19: Server Hosting


## **Applying Configuration Changes**

It should be noted that it is mandatory to click “Apply” button on right top of this page to save any changes (user, Email & Server hosting) done on this page. Without apply click those changes are not saved.

After successfully applying this configuration information

•	If it is for the first time after application deployment then user automatically lands on login page where user needs to login with the user name created. On click of apply but-ton after successful update of all this information password for login is sent to user using which user can now login to system.
•	If user is not interacting with this page for the very first time (i.e. app is already configured & user came on this page from side bar configuration click) then on clicking the “Apply” button, the user lands on Cluster dashboard.
