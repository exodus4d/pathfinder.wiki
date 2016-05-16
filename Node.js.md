#### If you are not planning to change the codebase, you don´t have to read on.

***

*PATHFINDER* comes along with a simple, [*Gulp*](http://gulpjs.com) based, build process.
There are two predefined *Gulp* tasks that will help you:
- `default` task is designed for *"continuous development"* environment
- `production` task is designed for *"production deployment"* environment

**1. Install [Node.js](https://nodejs.org) `>=v4.4.4` with [NPM](https://www.npmjs.com)** `>=v2.15.1`

> Hint: The *Windows* installer of *Node.js* will install *NPM* as well. You don´t have to install NPM afterwards.

- [Installing Node.js via package manager](https://nodejs.org/en/download/package-manager/)

**2. OPTIONAL: Install [npm-check-updates](https://www.npmjs.com/package/npm-check-updates)**

To keep all your node packages *up2date*, you should install this module. We do this installation global (-g) in order to easy access the "check for updates" function from the *SHELL*.

  ```
  npm install -g npm-check-updates
  ```

> This will **global** install **npm-check-updates** 


**3. Install all required node modules from the `/package.json`**

  ```
  $ npm install
  ```

> This will install all required modules and their dependencies **local** (`[PROJECT_ROOT]/node_modules/`)


