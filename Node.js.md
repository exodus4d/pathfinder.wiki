![Node Js](http://i.imgur.com/V724gwj.png)

#### If you are not planning to change the codebase, you don´t have to read on.

***

*PATHFINDER* comes along with a simple, [*Gulp*](http://gulpjs.com) based, build process.
There are two predefined *Gulp* tasks that will help you:
- `default` task is designed for *"continuous development"* environment
- `production` task is designed for *"production deployment"* environment

> *Gulp* is *NPM* module, therefore we need to install *Node.js* with *NPM* first.

**1. Install [Node.js](https://nodejs.org) `>=v6.0.1` with [NPM](https://www.npmjs.com)** `>=v3.8.6`

> Hint: The *Windows* installer of *Node.js* will install *NPM* as well. You don´t have to install *NPM* afterwards.

- [Installing Node.js via package manager](https://nodejs.org/en/download/package-manager/)

**2. Install [npm-check-updates](https://www.npmjs.com/package/npm-check-updates) [optional]**

To keep all your node packages *up2date*, you should install this module. We do this installation global (-g) in order to easy access the "check for updates" function from the *SHELL*.

  ```
  $ npm install -g npm-check-updates
  ```

> This will **global** install **npm-check-updates** 


**3. Install all required node modules from the `/package.json`**

  ```
  $ npm install
  ```

> This will install all required modules and their dependencies **local** (`[PROJECT_ROOT]/node_modules/`)

**4. Check installation**

- `$ node -v` should show the current *Node.js* version (e.g. `v6.1.0`)
- `$ npm -v` should show the current *NPM* version (e.g. `v3.8.6`)
- `$ npm list --depth=0` will list all **local** module installations. The output should look something like this:

```
G:\webpages\exodus4d\pathfinder>npm list --depth=0
pathfinder-eve@0.0.10 G:\webpages\exodus4d\pathfinder
+-- critical@0.7.2
+-- gulp@3.9.1
+-- gulp-clean@0.3.2
+-- gulp-gzip@1.3.0
+-- gulp-if@2.0.1
+-- gulp-jshint@2.0.1
+-- gulp-notify@2.2.0
+-- gulp-param@1.0.3
+-- gulp-plumber@1.1.0
+-- jshint@2.9.2
+-- jshint-stylish@2.2.0
+-- requirejs@2.2.0
`-- run-sequence@1.1.5
```


