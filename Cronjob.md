#### Cronjob documentation

Cronjobs in *PATHFINDER* are handled by [*xfra35/f3-cron*](https://github.com/xfra35/f3-cron), which is 3rd party extension for *Fat Free Framework*. If you are planing to add/edit Cronjobs, you probably want to check out the documentation.

You don´t have to care about the configuration for **each** job, this is already done in [cron.ini](https://github.com/exodus4d/pathfinder/blob/master/app/cron.ini). The only thing you have to do is to trigger the **main** Cron-path (see below) programmatically by a script.

***

#### Cronjob configuration
*PATHFINDER* requires some dynamic `system data` from *CCP*´s [XML APIv2](http://wiki.eve-id.net/APIv2_Page_Index).
This data should automatically be imported by a [*Cron-Job*](https://en.wikipedia.org/wiki/Cron).

Moreover, there are some predefined *Cron-Jobs* that handle some `db maintenance` jobs and clean up tasks.

You have to setup a **single** *Cron-Jobs* for this, that handles **all** other *Cron-Jobs* and works as a "*dispatcher*".
 - **Important**: Block user access to `[YOUR INSTALLATION]/cron` (e.g. by `.htaccess` or edit `cron.ini`)
 - Trigger `[YOUR INSTALLATION]/cron` by [*CLI*](http://php.net/manual/en/features.commandline.php) **every minute**, e.g create `cron.phpx`:

``` php
exec('wget -qO- /dev/null [YOUR INSTALLATION]/cron &> /dev/null', $out, $result);
echo "start:";
echo "Returncode: " .$result ."<br>";
echo "Ausgabe des Scripts: " ."<br>";
echo "<pre>"; print_r($out);
```
 - ... or use [*CURL*](http://php.net/manual/en/book.curl.php) for this ;)

> If the cron page  (`/cron`) times out, its usually OK. The Data will be continue to import in the background (async).

***

#### Alternative configuration (3rd party)

If you don´t have the option to configure Cronjobs for your webspace (e.g. shared hoster/server), you can use a "3rd party" Cronjob service for this. There are a lot services available e.g. [*easycron.com*](https://www.easycron.com/).