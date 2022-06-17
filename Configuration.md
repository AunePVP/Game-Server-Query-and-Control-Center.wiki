# Control a game server from the web
### In order to control your own game-server from the website, you need to create an ssh key and store the commands to control the server in a php file.
#### Create a file in html/server
```
touch <ServerID>.php
sudo chmod 640 <username>:<webserverusername>
```
#### Now open the file and add all the lines and replace everything between `<` and `>` with your data.
```
<?php
$sip = '<server ip>';
$sport = <your ssh port (most likely 22)>;
$susername = '<the username of your ssh connection>';
$keypathpub = '<the path where the public key is stored>';
$keypath = 'the path, where the private key is stored';
// Commands \\
$sstart = "<command to start the server>";
$sstop = "<command to stop the server>";
$srestart = "<command to restart the server>";
$sbackup = "<command to backup the server>";
$supdate = "<command to update the server>";```
# Settings

