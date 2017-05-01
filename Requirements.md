You currently need the following to install pathfinder correctly:

#### Server with *SSH* access
- **Nginx** (or *Apache*)
- **_PHP_ 7.x** or higher
- **Composer** ([https://getcomposer.org](https://getcomposer.org))
- **_PCRE_ 8.02** or higher (usually shipped with *PHP* package, but needs to be additionally updated on *CentOS* or *Red Hat systems*)
- mod_rewrite and mod_headers enabled
- **_GD_** libary (for Image plugin)
- **_cURL_**, sockets or stream extension (for Web plugin)
- **_Gzip_** compression

> *Lighttpd* configurations are also possible.
http://fatfreeframework.com/system-requirements

#### Database
To get *PATHFINDER* to work, you will need (at least) **two** databases. The first one is the [SDE](https://developers.eveonline.com/resource/static-data-export)
from *CCP*. The second database is *PATHFINDERS*´s own DB. Make sure, you have the correct DB export for your version!

- **_MySQL 5.6.x_** (or **_MariaDB_** equivalent**)

>Here is a list of links to *DSN* connection details for all currently supported engines in the *SQL* layer:
http://fatfreeframework.com/sql
