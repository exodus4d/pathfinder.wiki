#### .htaccess
The *.htaccess* file in the root dir is required, to get the *PHP* framework working currectly. If you dont want to use SSL (HTTPS) you should edit some of the rules in here.

***

#### Backend (PHP)

*PATHFINDER* is pretty easy to configure! If you are not planning "getting your hands dirty" with programming stuff,
you don´t have to change a lot. All configuration files can be found here:
- [config.ini](https://github.com/exodus4d/pathfinder/blob/master/app/config.ini) Main config **(DO NOT CHANGE)**
- [pathfinder.ini](https://github.com/exodus4d/pathfinder/blob/master/app/pathfinder.ini) Pathfinder config
- [cron.ini](https://github.com/exodus4d/pathfinder/blob/master/app/cron.ini) Cronjob config
- [routes.ini](https://github.com/exodus4d/pathfinder/blob/master/app/routes.ini) Routes config **(DO NOT CHANGE)**

> The default configuration should be fine in most cases. Edit all values with caution!

The pathfinder.ini file is the most important here. It uses a namespaced `[header]` syntax to define setting blocks and structure. Here are some config options of note:

* `BASE` is the full filesystem path to the application root on your server
* `URL` Is the URL to your app, without a trailing slash.
* `DB_DNS` Is a DSN format connection URI. You set your database engine type, host, and port here. You can set other options in this DSN, but make sure that you do not set any options that corrospond to the DB_* settings directly below this one.
* `DB_CCP_DNS` This is the same as the mainDB connection defined above it, but this db connection maps to a hosted copy of the Eve SDE
* `SMTP_*` These are used to send out emails, you will need an SMTP server login to make this work.

***

#### Frontend (JS)
There is **no** need to change any javascript configuration, except *Signature names* that can be changed/added
- [init.js](https://github.com/exodus4d/pathfinder/blob/master/js/app/init.js) Main config **(DO NOT CHANGE)**
- [signature_type.js](https://github.com/exodus4d/pathfinder/blob/master/js/app/config/signature_type.js) Signature mapping config **(DO NOT CHANGE)**
- [system_effect](https://github.com/exodus4d/pathfinder/blob/master/js/app/config/system_effect.js) System effect config **(DO NOT CHANGE)**

> If you found any *Signature Names* or other information missing in these files, please create an [Issue](https://github.com/exodus4d/pathfinder/issues) for that!
I´ll try to fix it with the next release.
If you still want to change anything in here, make sure to run the `build` process afterwards (see below).
