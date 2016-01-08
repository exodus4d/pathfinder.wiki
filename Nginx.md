![](http://i.imgur.com/JLSiv5O.png)

> Good coice! *Nginx* is prefered! :)

#### Remove .htaccess files (step 5)
*Nginx* does [not support](https://www.nginx.com/resources/wiki/start/topics/examples/likeapache-htaccess/) `.htaccess` files. -> remove them!

> Hint: One advantage from *Nginx* over *Apache* is, that `.htaccess` don´t have to be parsed on each request. -> This lowers *[TTFB](https://en.wikipedia.org/wiki/Time_To_First_Byte)*.

#### Server configuration (step 6)
The following example configuration is used in my "Production" environment. If you need a configuration for "Local" testing/developing please contact me ;). I run *PATHFINDER* in a [*Virtual-Host*](https://en.wikipedia.org/wiki/Virtual_hosting) configuration setup, based on "[hp5b](https://github.com/h5bp/server-configs-nginx)´s example config, on *Nginx* **v1.9.9** *(Released 2015-12-09)* and *PHP* **v7.0.1** *(Released 2015-12-17).

**Important: Some configuration options/values may vary between versions!**