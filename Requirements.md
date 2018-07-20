You currently need the following to install pathfinder correctly:

#### Server with *SSH* access
- **Nginx** (or *Apache*)
- **_PHP_** ≥ **`v7.x`**
- [**_Composer_**](https://getcomposer.org)
- **_PCRE_** ≥ **`v8.02`** or higher (usually shipped with *PHP* package, but needs to be additionally updated on *CentOS* or *Red Hat systems*)
- mod_rewrite and mod_headers enabled (_Apache_ only)
- **_Gzip_** compression enabled
- [**_GD_**](http://php.net/manual/en/book.image.php) _PHP_ extension
- [**_cURL_**](http://php.net/manual/en/book.curl.php) _PHP_ extension
- [**_ZMQ_**](http://zeromq.org/bindings:php) _PHP_ extension ≥ **`v1.1.3`**
- [**_ZeroMQ_**](http://zeromq.org/intro:get-the-software) installation ≥ **`v4.1.3`**

> *Lighttpd* configurations are also possible.
http://fatfreeframework.com/system-requirements

#### Database
- [**_MySQL_**](https://www.mysql.com) ≥ **`v5.7`** (or [**_MariaDB_**](https://mariadb.org) equivalent)

_PATHFINDER_ requires **two** databases. Both databases will get auto created during the [_Setup_](Setup) process.
1. DB **`pathfinder`** holds all _Pathfinder_ related data (e.g. mapped systems, scanned signatures, ...)
2. DB **`eve_universe`** holds all **static** _EVE_ data (e.g. solarSystems, wormholes, ...)

> **Hint:** _Pathfinder_ ≤ **`v1.3.5`** also required the official _SDE_ dump from _CCP_. This is **no longer** required! Since **`v1.4.0`** _Pathfinder_ had full _ESI_ API support. All **static** data is loaded over _ESI_ and cached in `eve_universe` DB.