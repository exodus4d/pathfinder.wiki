#### Subdirectory config for _Nginx_
In case you want to install _Pathfinder_ in a subdirectory `https://www.[DOMAIN].com/subdir` rather than on a TLD `https://www.[DOMAIN].com` you need to adjust your _Nginx_ config and *.ini files.

##### 1.`environment.ini` config file changes
- Add subdir name `/subdir` to `BASE` property. 
- `URL` still points to the TLD.

```INI
BASE      =   /subdir
URL       =   {{@SCHEME}}://local.pathfinder
```

##### 2.`pathfinder.conf` changes
Here are the required **adjustments** need to be done in your existing `pathfinder.conf` file: [wiki: pathfinder.conf](https://github.com/exodus4d/pathfinder/wiki/Nginx#2-server-configuration)

```Nginx
server {
    location / {                                                               ## [1]
        index index.php;
        try_files $uri $uri/ /index.php?$query_string;
    }

    location /subdir {                                                         ## [2]
        alias  	/var/www/pathfinder-w.space/public_html;                       ## [3]
        try_files $uri $uri/ @subdir;                                          ## [4]
	
        location ~ \.php$ {                                                    ## [6]
            try_files        $uri =404;
            fastcgi_pass     unix:/var/run/php-fpm/php-fpm.sock;               
            fastcgi_index    index.php;
            fastcgi_param    SCRIPT_FILENAME  $request_filename;               ## [7]
            include          fastcgi_params;
        }
    }

    location @subdir {
        rewrite /subdir/(.*)$ /subdir/index.php last;                          ## [5]
    }

    location ~ \.php$ {
        try_files        $uri =404;
        fastcgi_pass     unix:/var/run/php-fpm/php-fpm.sock;
        fastcgi_index    index.php;
        fastcgi_param    SCRIPT_FILENAME $document_root$fastcgi_script_name;   ## [8]
        include          fastcgi_params;
    }
}
```