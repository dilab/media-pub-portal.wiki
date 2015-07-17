## Install Media Pub Portal via Git
* Git clone git@github.com:dilab/media-pub-portal.git ~/media-pub-portal
* cd ~/media-pub-portal
* chmod -R 775 app/tmp/
* chmod -R 775 app/webroot/img/uploads
* Create database for Media Pub Portal 
* Import schema **app/Config/Schema/schema.sql** to the database created above
* cp app/Config/database.php.default app/Config/database.php (supply correct value)


## Default admin login
+ URL www.your-media-pub-portal.com/admin
+ Email: admin@gmail.com 
+ Password: password
+ Please update the password as soon as you have installed the application correctly.

