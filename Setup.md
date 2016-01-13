Once the [installation](Installation) is finished and you are able to see the *Login*-Form, you can continue with bootstrapping the databases. *PATHFINDER* requires **two** databases to work. The **main** database and the **Static Data Export** from *CCP*. 

There is a *Setup Dashboard* available, that will help you to create/update the **main** Pathfinder DB for you. The Dashboard can also be used for updating your database after a new release.

***

#### Setup Dashboard

> When you are updating your existing DB, make sure there is a backup made before!

The *Setup Dashboard* is enabled by default and will help you setting up **and** update your databases. Open the dashboard in your browser `www.[YOUR_DOMAIN]/setup`.

##### !Important Hint!

- You can´t break anything in here! :) There are just "create" and "update" functions available. There is **no** delete/drop function implemented! You can run the Setup process at any time you want, even multiple times. It will just check for updates. If everything is fine, the setup process will not delete or rebuild anything!

***
 
#### Next steps

- [*Database*](Database) Setup/Update
 - Setup/Update your databases.
- [*Cronjob*](Cronjob) (optional)
 - Setup a *Cronjob* that automatically updates your tables with the current *System-Jump/Kill* information from CCP´s API
- [*Invite System*](Invite System) (optional)
 - Setup a Invite System, to restrict access for new members
