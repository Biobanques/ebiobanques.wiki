# Install the tools
* Install Apache2
* Install PHP >5.3
* Install MongoDB > 2.4
* Install PECL mongo >= 1.5.0

# Install the webapplication
* Copy the php sources files into a folder
* Set the write permissions on the folder ./asset and ./protected/runtime
* Create a database ebiobanques

# Configure the application
* Copy the file CommonProperties_default.php to CommonProperties.php and set your properties

# Configure the cron tasks
* Add the cron  tasks to send email. For example for each 5 minutes, under unix environnment , use `crontab -e` then add
 `*/5 * * * * /var/www/vhosts/myhost/ebiobanques/protected/yiic sendmail &> /dev/null`
NB : Set the permission to apache to execute the command file /var/www/vhosts/myhost/ebiobanques/protected/yiic
* Do the same to add a crontask to apply the agregation process to build statistics : `00 6 * * 1-7 /var/www/vhosts/myhost/ebiobanques/protected/yiic createstats &> /dev/null`


 
