#### Subdirectory config for _Nginx_
In case you want to install _Pathfinder_ in a subdirectory `https://www.[DOMAIN].com/subdir` rather than on a TLD `https://www.[DOMAIN].com` you need to adjust your _Nginx_ config and *.ini files.

##### 1.`environment.ini` config file changes
- Add subdir name `/subdir` to `BASE` property. 
- `URL` still points to the TLD.

```
BASE                        =   /subdir
URL                         =   {{@SCHEME}}://local.pathfinder
```

##### 2.`pathfinder.conf` changes
Here are the required **adjustments** need to be done in your existing `pathfinder.conf` file: [wiki: pathfinder.conf](https://github.com/exodus4d/pathfinder/wiki/Nginx#2-server-configuration)

``````