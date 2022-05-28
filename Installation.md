## Install instructions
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
    id INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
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

## Add your own server.
Now you need your Battlemetrics Server_ID. First create an account [here](https://www.battlemetrics.com/account/register).
After you created your account, go to [this](https://www.battlemetrics.com/servers/add) link and follow the instructions.<br>
Now look at the link, the website forwarded you. E.g. https://www.battlemetrics.com/servers/ark/xxxxxx.<br>
Set this number in your `serverconf.php` file.