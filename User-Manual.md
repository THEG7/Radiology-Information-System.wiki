
[Registration/Security Module](http://127.0.0.1:8000/ris/register/)  
Provide the requested fields on the registration page, and press the register button. You will be notified if you are missing some information

[Login/Security Module](http://127.0.0.1:8000/ris/login/)  
Provide the username and password you used during registration and click sign in.  

[Home Page/Display/Search Module](http://127.0.0.1:8000/ris/)  
This module wraps together the display of the users records, and the display of user searches. Upon initial login the user is presented with all of their records with a preview of associated images. The security module ensures users only see their own records. Each record includes a thumbnail preview of associated images. When the previewed thumbnail is clicked, the user is redirected to a page of thumbnails of all the images associated with the record. When any of these thumbnails is clicked it will be displayed in the main viewing pane. Another click on the image will render it in its full size
The user can input keywords for a search in the search pane on the top right hand corner of the page. The user can specify time ranges in the dropdown menu that pops up when date-range is clicked
The user can logout at anytime by clicking the "Dropdown" button in the navigation bar and clicking "logout".  
The user can return to the home page at anytime by clicking on the title in the nav bar.  


[Upload Module](http://127.0.0.1:8000/ris/images/add/)  
This page provides the radiologist with a facility to upload images. It is available on record creation and it is also an option that can be selected on the a record in a table. To add files click on upload button and select your image.


[OLAP/Admin Module](http://127.0.0.1:8000/ris/olap/)  
To access this module the user will be redirected to an authentication page where they can login with their admin credentials (if they have one). After logging in as 'admin' the user will be presented with an interface to analyze the Radiology Records. The user can make selections in the drop down boxes for the specific data you wish to examine. Once selected press the "Analyze" button. A table with the requested data will be shown. 


[Admin Interface](http://127.0.0.1:8000/admin/)  
This is the overarching interface for managing all user information for the app. It includes all functionality of the main app and more. 



_Note that all links are for a locally served site using the Django development server._