# Install the Beta Code


## Requirements

You currently need the following to install pathfinder correctly:

Webserver (nginx, apache, etc)
PHP 5.3+
PHP+GD2
MySQL 5.x (Needs 2 free databases)
Ruby
Compass

## Pregame

Make sure all the above stuff is installed. Here is a shortcut for Debian/Ubuntu. Configuration help is not included.
```bash
sudo apt-get install -y php5 php5-gd ruby ruby-dev mysql-server nginx && gem install compass
```

## Main Install

Navigate to your desired install location and `git clone` the repo: 

```bash
git clone https://github.com/exodus4d/pathfinder.git .
```

### Config Files

The pathfinder.ini file is the most important here. It uses a namespaced `[header]` syntax to define setting blocks and structure. Here are some config options of note:

* `BASE` is the full filesystem path to the application root on your server
* `URL` Is the URL to your app, without a trailing slash.
* `DB_DNS` Is a DSN format connection URI. You set your database engine type, host, and port here. You can set other options in this DSN, but make sure that you do not set any options that corrospond to the DB_* settings directly below this one.
* `DB_CCP_DNS` This is the same as the mainDB connection defined above it, but this db connection maps to a hosted copy of the Eve SDE
* `SMTP_*` These are used to send out emails, you will need an SMTP server login to make this work.

## Bootstrapping the Main DB

This is a SQL dump of the main application database: https://gist.github.com/mglinski/d5c1a2f1e879e1f5b496. You should be able to copy these SQL commands directly into the main database, and get up and running.

## Bootstrapping the SDE DB

You also need to import the Eve SDE into the database specified in the DB_CCP_* settings. You can do this like the following:
```bash
wget https://www.fuzzwork.co.uk/dump/mysql-latest.tar.bz2
tar xf mysql-latest.tar.bz2
cd mysql-{}/
mysql -u -p __DATABASE_NAME__ < db_file.sql
```

## Configuring Nginx/Apache

There are hundreds of guides on how to configure apache/nginx to serve PHP sites. Use Google if you need help with this.

## Run the Site Cron

Visit your newly installed site and navigate to `/cron` to have the cron build out the missing automated data. If this page times out, its usually OK. The Data will be continue to import in the background.

# Notes

This database dump DOES NOT support all features. I did enough work to get things that I care about working. Here is a list of things I did not care enough about to get working with the missing DB info:

* Invite Codes are not supported, as are prolly a few obscure features with this DB dump.
* Possibly other things