## Use the installer
Copy this into your Terminal and press enter.
```
bash <(curl -s https://raw.githubusercontent.com/AunePVP/Game-Server-Query-and-Control-Center/main/install.sh)
```
Navigate with your arrow keys and press enter to submit. To focus ```<Ok>``` or ```<Cancel>```, press tab.

<br>

## Manual installation guide

Make sure, you have everything required installed.
* Webserver 
```nginx -v``` or ```apache2 -v```
* PHP (7.4 or newer)
```php -v```
* php-mbstring
```php -m```
* Curl
```curl --version```
* Mysql
```mysql --version```

#### Download and prepare the files.
Download the latest release [here](https://github.com/AunePVP/Game-Server-Query-and-Control-Center/releases) and move it to your web server directory **or** use your terminal:
```
cd </path/to/web-server/>
```
```
LOCATION=$(curl -s https://api.github.com/repos/AunePVP/Game-Server-Query-and-Control-Center/releases/latest \
| grep "zipball_url" \
| awk '{ print $2 }' \
| sed 's/,$//'       \
| sed 's/"//g' )     \
; curl -L -o download.zip $LOCATION
```
Unzip and delete the file
```
sudo unzip <filename>.zip && rm <filename>.zip
```
Create two required folders
```
mkdir <nameofdirectory>/query/cron
mkdir <nameofdirectory>/query/cron/cache
```
Set the correct permissions for the files
```
find <nameofdirectory> -type d -exec chmod 770 {} \;
find <nameofdirectory> -type f -exec chmod 640 {} \;
find <nameofdirectory>/html/type/arkse/ -type f -exec chmod 660 {} \;
```
Determine the user the web server is running as. (most likely **www-data**) Give the web server access to the files. 
```
sudo chown -R $USER:<webserverusername> <nameofdirectory>
```
If you don't want to run the web app in it's on directory (https://yourdomain.com/Game-Server-Query-and-Control-Center-1.0.0-alpha/index.php), move every file and directory into the current folder.
```
mv <nameofdirectory>/* .
rm -r <nameofdirectory>;
```
#### Create database
Log in to mysql
```
sudo mysql
```
Do you have a mysql user? If not:
```

```
## Cronjob
type crontab -e and insert this line:
```* * * * * cd /path/to/directory/query/&& php -f cron.php > /dev/null 2>&1```
## Settings