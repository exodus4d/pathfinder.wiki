

### Config Files

The pathfinder.ini file is the most important here. It uses a namespaced `[header]` syntax to define setting blocks and structure. Here are some config options of note:

* `BASE` is the full filesystem path to the application root on your server
* `URL` Is the URL to your app, without a trailing slash.
* `DB_DNS` Is a DSN format connection URI. You set your database engine type, host, and port here. You can set other options in this DSN, but make sure that you do not set any options that corrospond to the DB_* settings directly below this one.
* `DB_CCP_DNS` This is the same as the mainDB connection defined above it, but this db connection maps to a hosted copy of the Eve SDE
* `SMTP_*` These are used to send out emails, you will need an SMTP server login to make this work.

## Run the Site Cron

Visit your newly installed site and navigate to `/cron` to have the cron build out the missing automated data. If this page times out, its usually OK. The Data will be continue to import in the background.
