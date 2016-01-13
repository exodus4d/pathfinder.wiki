
#### Getting Started (step 1)
Make sure your server *environment* fulfils all [Requirements](Requirements). I assume that you have *[FTP](https://en.wikipedia.org/wiki/File_Transfer_Protocol)* or *[SSH](https://en.wikipedia.org/wiki/Secure_Shell)* access to your server/webspace and you can see a "dummy" *index.html*.

***

#### Main Install (step 2)
##### Option 1
Navigate to your desired install location and `git clone` the repo: 

```bash
git clone https://github.com/exodus4d/pathfinder.git
```

##### Option 2
- [Download](https://github.com/exodus4d/pathfinder/archive/master.zip) the latest version of *PATHFINDER*.
- `Un-zip` everything and push it to your webspace (e.g. use a *FTP* [client](https://filezilla-project.org/))

***

#### Set permissions (step 3)
It is **absolutely necessary** to add the folders `/logs` and `/tmp/cache` on the server (even if both are empty)! They are used for logging and temporary caching. These folders need `write` permission. Set them to **`0766`**. 
If write permission is not set correctly, you will get a `HTTP ERROR - 5xx`!

***

#### Server settings (step 4)
Depending on your web server, there is some additional configuration work to do. Make your choice and continue with these:

- Config: [*Nginx*](Nginx)
- Config: [*Apache*](Apache)

***

#### Configuration (*.ini) files (step 5)

test

#### Bootstrapping the (*CCP*) Static Data Export [SDE]

You also need to import the Eve SDE into the database specified in the DB_CCP_* settings. You can do this like the following:
```bash
wget https://www.fuzzwork.co.uk/dump/mysql-latest.tar.bz2
tar xf mysql-latest.tar.bz2
cd vanguard-[..] // go to the extracted folder
mysql -u root -p -e "create database vanguard"; // Create the SDE database.
mysql -u root -p __DATABASE_NAME__ < db_file.sql // Upload the sql file. It might be named like "mysql56-vanguard-[...].sql", Also replace "root" with your mysql user.
```

***

You don´t have to import *all* tables into your DB! *PATHFINDER* requires only the following:

```
- invTypes
- mapConstellations
- mapDenormalize
- mapLocationWormholeClasses
- mapRegions
- mapSolarsystems
```