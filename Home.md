Welcome to the hello-world wiki!##Installatiion steps for linux based machines

###1. Install virtual environment
     $ pip install virtualenv

###2. Create a new virtual environment and activate it
     $ virtualenv testEnv
     $ source testEnv/bin/activate

###3.Now create a database
    $ python manage.py migrate


###4. Generate random notifications initialization 
   - go to  wingify/notifications/urls.py and uncomment out this line "threading.Timer(5.0, create_notifications_at_random).start()
"
	
###5. Run the server
     $ python manage.py runserver 

###6. Access webpage at "http://localhost:8000/"
