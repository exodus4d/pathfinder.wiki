
#### Getting Started (step 1)
Make sure your server *environment* fulfils all [Requirements](Requirements) first. I assume that you have *[FTP](https://en.wikipedia.org/wiki/File_Transfer_Protocol)* or *[SSH](https://en.wikipedia.org/wiki/Secure_Shell)* access to your server/webspace and you can see a "dummy" *index.html*.

***

#### Main Install (step 2)
##### Option A
Navigate to your desired install location and `git clone` the repo: 

```bash
git clone https://github.com/exodus4d/pathfinder.git
```

> Make sure that "**master**" branch is selected!

##### Option B
- [Download](https://github.com/exodus4d/pathfinder/releases) the latest release of *PATHFINDER*.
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
