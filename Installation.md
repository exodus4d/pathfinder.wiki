
#### 1. Getting Started
Make sure your server *environment* fulfils all [Requirements](Requirements) first. I assume that you have *[FTP](https://en.wikipedia.org/wiki/File_Transfer_Protocol)* or *[SSH](https://en.wikipedia.org/wiki/Secure_Shell)* access to your server/webspace and you can see a "dummy" *index.html*.

***

#### 2. Get the code
##### Option A
Navigate to your desired install location and `git clone` the repo: 

```bash
$ git clone https://github.com/exodus4d/pathfinder.git
```

> Make sure that "**master**" branch is selected!

##### Option B
- [Download](https://github.com/exodus4d/pathfinder/releases) the latest release of *PATHFINDER*.
- `Un-zip` everything and push it to your webspace (e.g. use a *FTP* [client](https://filezilla-project.org/))

***

#### 3. Set permissions
Check your project directories and change/adjust permissions. Example: [project-structure](https://github.com/exodus4d/pathfinder#project-structure)

Check  `/logs` and `/tmp/cache`. Both folders will be empty at start but will be used for for logging and temporary caching. These folders need `write` permission. Set them to **`0766`**. 
If write permission is not set correctly, you will get a `HTTP ERROR - 5xx`!

***

#### 4. Install dependencies

Install all 3rd party dependencies, *PATHFINDER* depends on. [_Composer_](https://getcomposer.org) will install all stuff from `composer.json`. Run this command in your **project root dir**:
```bash
$ composer install
```
This creates a new folder `/vendor`. Make sure your Webserver user has **read** permissions for it.

***

#### 5. Server settings
Depending on your web server, there is some additional configuration work to do. Make your choice and continue with these:

- Config: [*Nginx*](Nginx) (recommended)
- Config: [*Apache*](Apache)
