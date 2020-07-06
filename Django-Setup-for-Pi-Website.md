# Django Initial Project Creation & setup as Apache2 server site 
**Helpful Tutorial  Libraries/Tools needed:**
* django [python]
* djangorestframework [python]
* pandas [python]
* virtualenv [python]
* opencv-contrib-python v4.1.0.25 [python] 
>NOTE:: At the date of development, newer versions had issues importing successfully.
* imutils [python]
* RPi.GPIO [python]
* vim [linux]
* apache2 [linux]
* apache2-dev [linux]
* apache2-mpm-worker [linux]
* libapache2-mod-wsgi-py3 [linux]

Django Setup

1. Create a folder to hold the entire project. mkdir [new_folder_name]
2. Go into that folder, cd (change directory), and run the following command:   

        django-admin.py startproject [project_name] .     

>NOTE:: The “.” At the end is to indicate the current directory as the project destination.  
3. Go into your [project_name]/settings.py and add your new project to the ‘INSTALLED_APPS’ section (be sure to follow it with a ‘,’).   

        INSTALLED_APPS = [
            'django.contrib.admin',
            'django.contrib.auth',
            'django.contrib.contenttypes',
            'django.contrib.sessions',
            'django.contrib.messages',
            'django.contrib.staticfiles',
            '[project_name]',
        ]  

 at the top of the file add the following line:  
        `from secret_settings import *` 
  
4. While in the settings.py file, copy the line that reads _"SECRET_KEY='[random_string_of_characters]'"_, then remove the line from the file.

5. Create a new file called _"secret_settings.py"_, and paste the copied line into that file, then save & close.  
  >NOTE:: This step is being done for security. We don't want our sites SECRET_KEY to be public.    
6. If the STATIC_ROOT variable does not exist in the file please add the following line to the end of the file:    
        `STATIC_ROOT = os.path.join( BASE_DIR, "static/")`   
7. Now you can cd into your new [project_name] folder and make sure to migrate all changes:   
         `../manage.py makemigrations ../manage.py migrate  `   

  >NOTE:: Migrations are Django’s way of propagating changes you make to your models (adding a field, deleting a model, etc.) into your database schema. Schema - the organization or structure for a database. The activity of data modeling leads to a schema.   

8. Create a super user so you can login through the app when it’s running:   
        `../manage.py createsuperuser`  
9. Setup the static files directory for the admin app:   
        `../manage.py collectstatic`   
     Answer yes to the question provided.   
  >NOTE:: This will only work if you have a STATIC_ROOT variable defined in the settings.py file.   
10. Now you should be able to test the django app:    
        `../manage.py runserver`  
11. If you do not already have a .gitignore file in the root folder, or 'most top'/'main folder', repository create one. In that file
add:   
        `secret_settings.py`   
  >NOTE:: This is to ensure the SECRET_KEY is not mistakenly published in the public repository.   

**Apache**
1. Edit the following file : /etc/apache2/sites-available/000-default.conf  
 Add the following below line 27 but before _"< /VirtualHost>"_:  
  
         Alias /static /home/pi/[project_folder]/static
            <Directory “/home/pi/[project_folder]”>
            Require all granted
                <Files “[app_directory]/wgsi.py”>
                    Require all granted
                </Files>
            </Directory> 

        WSGIDaemonProcess [app_name] python-path=/home/pi/[project_folder] python-home=/home/pi/[project_folder]/[app_virtual_env]
        WSGIProcessGroup [app_name]
        WSGIScriptAlias / /home/pi/[project_folder]/[app_directory]/wsgi.py  

>NOTE:: Be sure that wsgi is installed, the following can be ran to double check if it is installed “sudo a2enmod wsgi”. If this isn’t done correctly you will observe errors when starting the apache2 server. 
2. Then the access should be given to the needed paths and files:   
        `chmod g+w ~/dvds/db.sqlite3`   
        `chmod g+w ~/dvds`   
        `sudo chown :www-data db.sqlite3`   
        `sudo chown :www-data ~/dvds`     
3. Now when you start the server the default site should now be your django site:    
        `sudo service apache2 restart`
4. For access from other systems on the same network you will have to add names to the ALLOWED_HOSTS list in the settings.py file:    

        `ALLOWED_HOSTS = [ ‘raspberrypi’, ‘specific_ip_address_if_needed’, etc.]`  
>NOTE:: If you have issues you can check the error log vim /var/log/apache2/error.log. The last line should explicitly describe errors should you have any. 
5. Restart the server for the pi:   
       `sudo service apache2 restart`

6. Due to the RPi.GPIO library user restrictions, in most cases to make changes to the GPIO pins would require root user access (using sudo to run scripts). However, while running over a network connection via apache2 access will be required to control via the browser. Apache2 is ran as user "www-data". So to give that "user" access, the following command can be ran in the terminal:   
        `sudo www-data adduser gpio`   

>NOTE::Then the pi needs to be rebooted for the changes to take effect.