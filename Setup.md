Once the [Installation](Installation) is finished and you are able to see the *Login*-Form, you can continue with bootstrapping the databases. (→ check [Requirements](Requirements))

There is a **Setup Dashboard** page available, that will help you to create/update both required databases for you. This. dashboard can also be used for updating your database after a new release.

***

#### Setup Dashboard

> **Important**: When updating your existing DB, make sure there  is a backup available (just in case, ... )!.

The *Setup Dashboard* is enabled by default and will help you setting up **and** update your databases. Open the dashboard in your browser: **`www.[YOUR_DOMAIN]/setup`**.

> **Hint:** You can´t break anything in here! :) There are just "create" and "update" functions available. There is **no** delete/drop function implemented! You can run the Setup process at any time you want, even multiple times. It will just check for updates. If everything is fine, the setup process will not delete or rebuild anything!

***
 
#### Next steps

- [*Database*](Database) Setup/Update
- [*Cronjob*](Cronjob) Setup
   - Setup a *Cronjob* that automatically updates your tables with the current *System-Jump/Kill* information from CCP´s API. This will also keeps your `eve_universe` DB up2date, where all static _EVE_ universe data is cached from _ESI_.
- [*Security*](Security) Protext `/setup`page
