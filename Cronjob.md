*PATHFINDER* requires some data (e.g. system jumps/kills) from *CCP*´s [XML APIv2](http://wiki.eve-id.net/APIv2_Page_Index).
This data should automatically be imported by a **[cronjob](https://en.wikipedia.org/wiki/Cron).**. 

You have to set up this cronjob in order to get the data, and run some DB-cleaning tasks. The setup is pretty easy but requires *SSH* access to your server. If you are not familiar with **crontab** on Unix systems, please read this [guide](https://www.digitalocean.com/community/tutorials/how-to-use-cron-to-automate-tasks-on-a-vps).

You have to setup a **single** cronjob for this, that handles **all** other cronjobs (like a "*dispatcher*").
 - Cronjob URL: `[YOUR_DOMAIN]/cron` (e.g. https://www.pathfinder-w.space/cron)
 - Cronjob execution/trigger time: **every minute**

> **Hint:** 
- If the cronjob  (`/cron`) times out, its usually OK. The Data will be continue to import in the background (async).
- When your cronjob is set up properly, it will take up to 1h until the first data import starts.

***

#### Setup the *Pathfinder* cronjob

##### Option A - [preferred]

If you have *SSH* access to your server, the best way to do this is by using `crontab* for this.

- `$ crontab -e` will show your current crontab file. Each row represents a cronjob. If you haven´t set up any cronjob bevore, it is probably empty ;)
- Add the following line to this file. Don´t forget to replace the project path!

 ```
* * * * * cd /var/www/pathfinder.com/public_html; php index.php /cron >> /var/log/cron-www/pathfinder.log 2>&1
 ```

 > **Hint:** The log file path at the end is *optional*. This will log any output (e.g. errors) to a *.log file.

 > **Important**: Block user access to `[YOUR_DOMAIN]/cron` (e.g. by a `.htaccess` file). Crontab will trigger `index.php` bei *CLI*. If you don´t want to use `.htaccess` files (e.g. using *Nginx* server), you could alternatively edit `cron.ini` end set "web" access to "false.

##### Option B

If you don´t have *SSH* access for your installation (e.g. shared webhosting) but your admin interface provides cronjob options. You could try to add a new file `cron.phpx` to your webspace, which is accessible for the server. 

> **Hint:** Check your `php.ini` file, if you are allowed to use `exec();`!

- cron.phpx file:

  ``` php
exec('wget -qO- /dev/null [YOUR_DOMAIN]/cron &> /dev/null', $out, $result);
echo "start:";
echo "Returncode: " .$result ."<br>";
echo "Ausgabe des Scripts: " ."<br>";
echo "<pre>"; print_r($out);
  ```
- Add this file to your Admin cronjob interface and trigger it **every minute**.

##### Option C - [3rd party]

If you don´t have the option to configure cronjobs for your webspace (e.g. shared web hoster), you can use a "3rd party" cronjob service for this. There are a lot services available e.g. [*easycron.com*](https://www.easycron.com).

***

#### Custom cronjobs [optional]

If you want to add additional cronjobs for **Pathfinder** please read:

Cronjobs in *PATHFINDER* are handled by [*xfra35/f3-cron*](https://github.com/xfra35/f3-cron), which is 3rd party extension for *Fat Free Framework*. If you are planing to add/edit custome cronjobs, you probably want to check out the documentation.

You don´t have to care about the configuration for **each** job, this is already done in [cron.ini](https://github.com/exodus4d/pathfinder/blob/master/app/cron.ini). you could add your custom cronjob to this file.
