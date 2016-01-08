![](http://i.imgur.com/WlYbTck.png)

Hint: If you have the chance to use [*Nginx*](http://nginx.org/) as webserver, please do it! (Better performance,... )

#### .htaccess configuration

The `.htaccess` file (which is part or this Repository) should be located in your `DocumentRoot` (e.g. `/var/www/pathfinder/.htaccess`). This file is **required** by *Apache*! It is used for *rewriting* and *caching* rules.

###### IMPORTANT:
> There are **two** predefined configuration files available (`.htaccess` and `.htaccess_HTTP`). The **default** configuration file (`.htaccess`) is optimized for *HTTPS*! If you have to stuck with *HTTP*, **delete** .htaccess and **rename** `.htaccess_HTTP` to `.htaccess`.

##### Option 1: *HTTPS over SSL* ([info](https://en.wikipedia.org/wiki/HTTPS))
If you are using a **secure** *HTTPS* connection (like me), you probably don´t have to change anything :).

##### Option 2: *HTTP* ([info](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol))
If not, you will probably have to change some of the *rewrite* rules:

WIP....