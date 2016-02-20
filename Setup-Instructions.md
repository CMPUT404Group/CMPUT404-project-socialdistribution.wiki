Welcome to the CMPUT404-project-socialdistribution wiki!

1) Clone the repo

In the repo directory:

2) Create a virtual environment
+ virtualenv venv
+ source venv/bin/activate

3) Install requirements
+ pip install -r requirements.txt

4) Run migrations
+ python manage.py makemigrations
+ python manage.py migrate

5) Heroku Stuff   
  First make sure heroku and heroku dev tools installed
+ on personal machine can do this: wget ­O­ https://toolbelt.heroku.com/install­ubuntu.sh | sh 
+ on lab machine need do this(can't sudo apt-get): gem install ­­user­install heroku   
+ heroku create [name you select]
+ git push heroku master
+ heroku ps:scale web=1
+ heroku open   

To update your Heroku with new commits:     
1) Make your commits as usual   
2) git push heroku master

To run website locally:
+ heroku local   
or
+ python manage.py runserver   
    then navigate to loopback uri: http://127.0.0.1:8000
