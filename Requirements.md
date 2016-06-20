You currently need the following to install pathfinder correctly:

#### *Apache* or *Nginx*
- *PHP* 5.6 or higher (***PHP* 7.x preferred**)
- *PCRE* 8.02 or higher (usually shipped with *PHP* package, but needs to be additionally updated on *CentOS* or *Red Hat systems*)
- mod_rewrite and mod_headers enabled
- *GD* libary (for Image plugin)
- *cURL*, sockets or stream extension (for Web plugin)
- *Gzip* compression

> *Nginx* and *Lighttpd* configurations are also possible.
http://fatfreeframework.com/system-requirements

#### Database
To get *PATHFINDER* to work, you will need (at least) **two** databases. The first one is the [SDE](https://developers.eveonline.com/resource/static-data-export)
from *CCP*. The second database is *PATHFINDERS*´s own DB. Make sure, you have the correct DB export for your version!

- mysql: *MySQL* 5.6.x
- sqlite: *SQLite* 3 and *SQLite* 2
- pgsql: *PostgreSQL*
- sqlsrv: *Microsoft SQL Server* / *SQL Azure*
- mssql, dblib, sybase: FreeTDS / Microsoft SQL Server / Sybase
- odbc: *ODBC* v3
- oci: *Oracle*

>Here is a list of links to *DSN* connection details for all currently supported engines in the *SQL* layer:
http://fatfreeframework.com/sql
