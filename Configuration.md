*PATHFINDER* is pretty easy to configure! If you are not planning "getting your hands dirty" with programming stuff,
you don´t have to change a lot. All configuration files can be found here:
- [config.ini](https://github.com/exodus4d/pathfinder/blob/master/app/config.ini) Framework config **(No changes required)**
- [environment.ini](https://github.com/exodus4d/pathfinder/blob/master/app/environment.ini) DB/SSO/ESI/SMTP config
- [pathfinder.ini](https://github.com/exodus4d/pathfinder/blob/master/app/pathfinder.ini) Pathfinder config
- [cron.ini](https://github.com/exodus4d/pathfinder/blob/master/app/cron.ini) Cronjob config **(No changes required)**
- [requirements.ini](https://github.com/exodus4d/pathfinder/blob/master/app/requirements.ini) Requirements **(No changes required)**
- [routes.ini](https://github.com/exodus4d/pathfinder/blob/master/app/routes.ini) Routes config **(No changes required)**

> The default configuration should be fine in most cases. Edit all values with caution!

The **pathfinder.ini** and **environment.ini** are the most important. They use a namespaced `[header]` syntax to define setting blocks and structure. Here are some config options of note:

***

> **IMPORTANT:** You can either **edit** the `*.ini` files **in place**(original files) **or** add your custom `*.ini` files to a location set in `config.ini` and overwrite default settings. Add: `conf/` dir and add config files. Create this folder in _project_root/conf_ with proper permissions!

#### Custom `conf/pathfinder.ini`

**DO NOT** blind copy&paste the existing file. Overwrite **only those** values you need to. Otherwise you will not get possible config changes with future updates. Keep the existing file structure intact (add section headlines e.g. `[PATHFINDER.LOGIN]`). 

E.g. overwrite default _cookie expire_ value, add:

```
[PATHFINDER.LOGIN]
COOKIE_EXPIRE               =   60
```

#### Custom `conf/environment.ini`

You **HAVE TO** set **all** values from the orig. `app/environment.ini` file to your custom `environment.ini` file, that belong to your `[ENVIRONMENT]` section. The orig. config file is **ignored** when `conf/environment.ini` exists (even if it´s empty) - no overwriting possible.