![](http://i.imgur.com/JLSiv5O.png)

> Good choice! *Nginx* is prefered! :)

#### Remove .htaccess files (step 5 optional)
*Nginx* does [not support](https://www.nginx.com/resources/wiki/start/topics/examples/likeapache-htaccess/) `.htaccess` files. -> remove them!

> Hint: One advantage from *Nginx* over *Apache* is, that `.htaccess` don´t have to be parsed on each request. -> This lowers *[TTFB](https://en.wikipedia.org/wiki/Time_To_First_Byte)*.

***

#### Server configuration (step 6)
The following example configuration is used in my "Production" environment. If you need a configuration for "Local" testing/developing please contact me ;). 

I run *PATHFINDER* in a [*Virtual-Host*](https://en.wikipedia.org/wiki/Virtual_hosting) setup, based on "[hp5b](https://github.com/h5bp/server-configs-nginx)"´s example conf files, on *Nginx* **v1.9.9** *(Released 2015-12-09)* and *PHP* **v7.0.1** *(Released 2015-12-17)* over *[HTTP/2](https://en.wikipedia.org/wiki/HTTP/2)*.

**Important: Some configuration options/values may vary between versions! Do not blind copy&paste my configuration, some options/values depend on your server hardware!**

###### HTTP config (my [nginx.conf](https://gist.github.com/exodus4d/c57064ac55e64b831a31))
In detail:
- Set server user to `nginx`
- Set `worker` options (depends on your hardware)
- Set global `logging` options (path, format,...)
- Set `charset` options
- Set `timeout` options
- Set `buffer` options
- Set global `file_cache`options
- Enable `gzip`
- Set `gzip` options
- Optimize `TCP` settings for *Single Page Apps*
- Include main server configs (e.g. `sites_enabled/pathfinder.conf`, see below)

###### Server config (my [pathfinder.conf](https://gist.github.com/exodus4d/791f2742e6b2ee5ef481))
In detail:
- Rewrite *non* `www.` to `www.`
- Rewrite `http://` to `https://`
- Enable *[HTTP/2](https://en.wikipedia.org/wiki/HTTP/2)* protocol
- Listen to `https://www.pathfinder-w.space`
- Set `ssl` options for certificates
- Include basic `ssl.conf`
- Set `access_log` and `error_log` options
- Dispatch all requests to `index.php`
- Set *PHP* `fastcgi` options
- Include basic `fastcgi_params`
- Include *hp5b* `basic.conf`

> Hint: Don´t forget to restart your server after config change.

**If you can see the "Landingpage" with the "Login"-form on `https:/www.[YOUR_DOMAIN]`. You are done! :)**



