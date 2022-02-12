## You can configure your Game Server Query and Control Center in the config file.
To edit the file move to the folder html.
```
cd html
```
And open the file.
```
sudo nano config.php
```

***

| Name | Description | Learn more |
| --- | --- | --- |
| $path | Path to your website. If you want this website to run in a subfolder,<br>you need to set the path here or some links won't work. | [Path](https://github.com/AunePVP/Game-Server-Query-and-Control-Center/wiki/Configuration#path) 
| $css_template | You can use `dark` or `light` or build your custom css Template. | test |
| $authentication | Sets whether you have to be logged in to control the server. You can<br>use `True` and `False`. | test |
| $create_users | Enable or disable the registration. Use `True` or `False`. | test |
| $steamwebapi_key | You need a Steam Web API Key for this Website. | test |

***
## Path

### Path to your website. If you want this website to run in a subfolder, you need to set the path here or some links wont work.<br>
**Example:**<br>
You store your normal website at _/var/www/yourdomain.com/_ and you want this website in a folder e.g:<br> _/var/www/yourdomain.com/gameserver_<br>

Your path would be:<br>_/gameserver_<br>
`$path = "/gameserver";`<br>

If you don't need it, you can use `/`<br>
` $path = "/";`

***
