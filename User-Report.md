##### Please note this site was built and tested in Chrome. We do not support any other browsers.

[Registration/Security Module](http://127.0.0.1:8000/ris/register/)  
Provide the requested fields on the registration page, and press the register button. You will be notified if you are missing some information

[Login/Security Module](http://127.0.0.1:8000/main/login/)  
Provide the username and password you used during registration and click sign in.  

[Home Page/Display/Search Module](http://127.0.0.1:8000/ris/)  
This module wraps together the display of the users images, and the display of user searches. Upon initial login the user is presented with all of their images, and a list of the most viewed images. The user can scroll through the images. When an image thumbnail is clicked it will be displayed in the main viewing pane on the left side of the screen. If the image is owned by the user they will be able to modify all the fields pertaining to the image by clicking on the field names below the image. Clicking the checkbox submits the newly inputted data. Clicking the x closes the editing function and leaves the original data unmodified. If the user wishes to delete the image they can hover over the large image display and a delete button will appear in the top left corner. 

If the user chooses to display an image which they do not own (for ex. search results or a "top image") they will be unable to edit any fields. 

The user can choose the type of search they want to perform by clicking the dropdown arrow on the green search button at the top of the page. "Full text search" searches the image description, subject, and location based on the boostings provided in the project spec. To perform a full text search click the drop down, click full text, enter your search terms, and press the search button. The other options "All Images: Newest First" and "All Images: Oldest First" can be clicked to perform a time ordered query. If the user wishes to specify a particular time window they can click the choose dates button and select the dates they wish to limit the search by.  

The user can logout at anytime by clicking the "Dropdown" button in the navigation bar and clicking "logout".  

The user can return to the home page at anytime by clicking the "Home" button in the nav bar.  


[Security/Group Management Module](http://127.0.0.1:8000/main/group_management/)  
This page can be accessed by clicking the "Manage Groups" link the in navigation bar at the top of all pages.  
This module allows the user to create groups and add members to the groups. Start by placing a group name in the "Enter a new group name" field. Then press the "Add New Group" button. The group members of the group name highlighted in blue are displayed on the right side of the page under the "Your Group Members" heading. To add members select someone from the "Select a user" selection box. Add the user with optional "notice" field by pressing the "Add User To Group" button". To delete members from a group click the "remove" button. To delete groups click the "remove" button on the group.

[Upload Module](http://127.0.0.1:8000/main/upload/)  
This page provides the user with a facility to upload images. The user must enter any photo details they wish to be added to there uploaded images BEFORE adding the files to the upload module. To add files click on the section labelled "Drop files to upload". Once the uploads are complete you will be prompted to go back to the home page and see your uploaded images or to upload more images. Security defaults to "private".  


[OLAP/Admin Module](http://127.0.0.1:8000/main/olap/)  
To access this module the user must login from the login page with user name 'admin' password 'admin'. After logging in as 'admin' the user will be presented with all the images that have been uploaded in the database. To do an OLAP analysis press the "OLAP" button at the top right of the screen. Click this link to visit the OLAP page. Make selections in the drop down boxes for the specific data you wish to examine. Once selected press the "Display" button. A table with the requested data will be shown. 

[Help Menu](https://github.com/sobolews/391_project/wiki/User-Manual)  
The user can access this document at anytime in the app by clicking "More Options" in the navigation bar, and then clicking help.  


[Admin Notes](http://54.68.19.92:8000/admin/)  
Note that for the admin to see the number of images each user has and manage individual items in the system they will have to click the "More Options" link in the navbar on the homepage and then click the "Admin Panel" option.




















_Note that all links are for a locally served site using the Django development server._