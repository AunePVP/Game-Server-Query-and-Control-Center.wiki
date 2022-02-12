Welcome to the Game-Server-Query-and-Control-Center wiki!

## Requirements
* Webserver
* PHP
* Mysql
* Steam Web API Key (You will create one later if you follow these instructions)
## Install instructions
First you need to create a database. Login to mysql with `sudo mysql`<br>
Then create a new database. Edit `db_name` with your own chosen name.
```
CREATE DATABASE db_name;
```
Select the table. Use the name you chose instead of `db_name`.
```
use db_name;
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
Search for this and edit it as described in the file.
```
define('DB_SERVER', 'localhost');
define('DB_USERNAME', 'root');
define('DB_PASSWORD', '');
define('DB_NAME', 'demo');
```
