# Control a game server from the web
**In order to control your own game-server from the website, you need to create an ssh key and store the commands to control the server in a php file.**
**Create a file in html/server**
```
touch <ServerID>.php
sudo chmod 640 <username>:<webserverusername>
```
**Now open the file and add all the lines and replace everything between `<` and `>` with your data.**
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
$supdate = "<command to update the server>";
```

# See logs and live console (Will be in the next release)
**There are three ways, how to retrieve the logs from your external game-server.**
- SCP Copy
- Rsyslog
- Lightweight webserver on the remot machine

**SCP** is not recommended. It is the easiest to setup, though.
If there are only one or two people watching the logs at the same time, you can use SCP without any doubt. If there are more than two or three users, at the same time, I wouldn't recommend using SCP for retrieving the live logs.<br>
**Rsyslog** is lightning fast and requires way less performance than using SCP. It's harder to setup though and I won't explain how to setup.<br>
**Webserver** is also fast. The webserver on the remote machine exposes the logs to the web, if the ip address matches with the set address. I recommend this way, as it is easy to setup and fast. 


# Settings
