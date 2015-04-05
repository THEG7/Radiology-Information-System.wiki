##### Please note the following instructions are intended for Mac OS 10.10

#### Install Postgresql

Install PostgreSQL:  
    ```$ sudo apt-get install postgresql```
  
 or [Download and Install](http://postgresapp.com/documentation/install.html)
   

Install the development extension of postgres  
      ```$ sudo apt-get install libpq-dev```

 or [http://postgresapp.com/documentation/cli-tools.html](for Mac OS)

Wait for installation to complete. Once installed type the following where $USER is your system username:  
     ```sudo -u psql createuser --superuser $USER```    

To open psql type:  
     ```sudo -u psql```  

Enter a password in psql, replace $USER with system username as above:  
     ```\password $USER``` 
  
Create database for your current user, replace $USER with system username as above  
     ```create database $USER;```    

Press control-d to logout of the psql prompt and get back to the system command line.  
Try typing 
 ```$ psql``` 
 at the system prompt and ensure you can login to the psql prompt again if you can't redo the above steps.  

Create the database for the app, to do so ensure you are logged back into psql and type:    
     ```create database ris_db;```  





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

Outside of your virtualenv,cd the setup script, (located at Radiology-Information-System/tables.sql) 

Login to postgres database as created user 
    ```$ psql -d ris_db -U myuser```

psql -d mydb -U myuser
run the setup script, (located at Radiology-Information-System/tables.sql) 
    ```\i tables.sql```

Logout

Next:

Reactivate your virtual environment and install django
    $ pip install django

git clone repository into your workspace  
    ```$ git clone https://github.com/lanre-ade/Radiology-Information-System.git```

cd into to the project  
    ```$ cd Radiology-Information-System```

Finally install the project dependencies:  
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
    ```\connect ris_db```  


Exit Postgres and start the server from the system command line. The manage.py file is located in "/391_project/project_391/manage.py" so navigate to this directory before running the command.
    ```$ python manage.py runserver```  

Point your web browser to the following link, and register yourself as user and follow the prompts.
    http://127.0.0.1:8000/ris/register
