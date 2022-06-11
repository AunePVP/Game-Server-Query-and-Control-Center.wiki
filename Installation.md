## Use the installer
Copy this into your Terminal and press enter.
```
bash <(curl -s https://raw.githubusercontent.com/AunePVP/Game-Server-Query-and-Control-Center/main/install.sh)
```
Navigate with your arrow keys and press enter to submit. To focus ```<Ok>``` or ```<Cancel>```, press tab.

<br>

## Manual install walkthrough
First you need to create a database. Login to mysql with `sudo mysql`<br>
Then create a new database. Edit `db_name` with your own chosen name.
```
CREATE DATABASE db_name;
```
Select the table. Use the name you chose instead of `db_name`.
```
USE db_name;
```
After this you need to create a table.
```
CREATE TABLE users (
    id INT auto_increment PRIMARY KEY AUTO_INCREMENT, 
    username VARCHAR(100) NOT NULL, 
    password VARCHAR(100) NOT NULL, 
    server JSON NOT NULL 
);
```

Move to the html on your webserver and edit the config.php file.
```
cd html
sudo nano config.php
```
Search for this and edit it as described in the file. Dont forget to change "YourSavePassword" to a save password.
```
define('DB_SERVER', 'localhost');
define('DB_USERNAME', 'user');
define('DB_PASSWORD', 'YourSavePassword');
define('DB_NAME', 'demo');
```
## Cronjob
type crontab -e and insert this line:
```* * * * * cd /path/to/directory/query/&& php -f cron.php > /dev/null 2>&1```
## Settings