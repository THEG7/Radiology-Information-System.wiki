##### Please note the following instructions are intended for Mac OS 10.10

#### Install Postgresql

1. 1. Install PostgreSQL:  
1.     ```$ sudo apt-get install postgresql```
1.  
1. or [Download and Install](http://postgresapp.com/documentation/install.html)
1.   

1. 2. Install the development extension of postgres  
1.      ```$ sudo apt-get install libpq-dev```

1. or [http://postgresapp.com/documentation/cli-tools.html](for Mac OS)

1. 3. Wait for installation to complete. Once installed type the following where $USER is your system username:  
1.     ```sudo -u psql createuser --superuser $USER```    

1. 4. To open psql type:  
1.     ```sudo -u psql```  

1. 5. Enter a password in psql, replace $USER with system username as above:  
1.     ```\password $USER``` 
1.  
1. 6. Create database for your current user, replace $USER with system username as above  
1.     ```create database $USER;```    

1. 7. Press control-d to logout of the psql prompt and get back to the system command line.  
1. Try typing 
1. ```$ psql``` 
1. at the system prompt and ensure you can login to the psql prompt again if you can't redo the above steps.  

1. 8. Create the database for the app, to do so ensure you are logged back into psql and type:    
1.     ```create database ris_db;```  







#### Install Virtualenv (Ensure you are back at the system command prompt and not in psql)

[Virtual Env Installation Instructions](https://virtualenv.pypa.io/en/latest/installation.html)

Next:  

    ```$ virtualenv ris```

This installs a fresh environment for python and pip that you only use when working
on this project. 

    ```$ source ris/bin/activate```

This activates the environment. From now on if you're working on the project,
make sure you're in the virtualenv.

    $ deactivate                    # to leave virtualenv


Next:

    $ pip install django

git clone repository into your workspace  
    ```$ git clone https://github.com/lanre-ade/Radiology-Information-System.git```

cd into to the project  
    ```$ cd Radiology-Information-System```

Finally install the project depe
ndencies:  
    ```$ pip install -r requirements.txt```  

## To Run 
cd into to the main directory  
    ```$ cd RIS```  

Sync the server  
    ```$ python manage.py syncdb```    

When prompted as to whether you want to define superusers type yes. Name 'admin' password 'admin'.  

*** Note that if you are prompted for a password navigate to the settings.py file and enter your password
in the "DATABASES" object. ***

Once the sync has been performed successfully all the tables for the database have been created. You now need to run our setup script on the database. Navigate to the directory with the "db_setup_script.sql"(located at 391_project/db_setup_script.sql) and open psql again. Once at the psql prompt type:
    ```\connect web_prj_db```  
 
Run the setup script, (located at 391_project/db_setup_script.sql) the path is relative to the directory you ran the psql command in to start Postgres.    
    ```\i db_setup_script.sql```

Exit Postgres and start the server from the system command line. The manage.py file is located in "/391_project/project_391/manage.py" so navigate to this directory before running the command.
    ```$ python3 manage.py runserver```  

Point your web browser to the following link, and register yourself as user and follow the prompts.
    http://127.0.0.1:8000/main/register/
##### Please note the following instructions are intended for Ubuntu 14.04.

#### Install Postgresql

Open a terminal and type:  
    ```$ sudo apt-get install postgresql``` 

Install the development extension of postgres  
     ```$ sudo apt-get install libpq-dev```  

Wait for installation to complete. Once installed type the following where $USER is your system username:  
    ```sudo -u postgres createuser --superuser $USER```    

To open psql type:  
    ```sudo -u postgres psql```  

Enter a password in psql, replace $USER with system username as above:  
    ```\password $USER``` 
 
Create database for your current user, replace $USER with system username as above  
    ```create database $USER;```    

Press control-d to logout of the psql prompt and get back to the system command line.  
Try typing 
```$ psql``` 
at the system prompt and ensure you can login to the psql prompt again if you can't redo the above steps.  

Create the database for the app, to do so ensure you are logged back into psql and type:    
    ```create database web_prj_db;```  







#### Install Virtualenv (Ensure you are back at the system command prompt and not in psql)

med successfully all the tables for the database have been created. You now need to run our setup script on the database. Navigate to the directory with the "db_setup_script.sql"(located at 391_project/db_setup_script.sql) and open psql again. Once at the psql prompt type:
    ```\connect web_prj_db```  
 
Run the setup script, (located at 391_project/db_setup_script.sql) the path is relative to the directory you ran the psql command in to start Postgres.    
    ```\i db_setup_script.sql```

Exit Postgres and start the server from the system command line. The manage.py file is located in "/391_project/project_391/manage.py" so navigate to this directory before running the command.
    ```$ python3 manage.py runserver```  

Point your web browser to the following link, and register yourself as user and follow the prompts.
    http://127.0.0.1:8000/main/register/