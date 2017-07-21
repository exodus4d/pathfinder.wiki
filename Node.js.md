![Node JS](http://i.imgur.com/V724gwj.png)

#### If you are not planning to change the codebase, you don´t have to read on.

***

*PATHFINDER* comes along with a simple, [*Gulp*](http://gulpjs.com) based, build process.
There are two predefined *Gulp* tasks that will help you:
- `default` task is designed for *"continuous development"* environment
- `production` task is designed for *"production deployment"* environment

> *Gulp* is a *NPM* module, therefore we need to install *Node.js* with *NPM* first.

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
pathfinder-eve@1.2.4 H:\webpages\pathfinder
+-- file-extension@3.1.2
+-- flat@2.0.1
+-- gulp@4.0.0-alpha.2 (git://github.com/gulpjs/gulp.git#38246c3f8b6dbb8d4ef657183e92d90c8299e22f)
+-- gulp-brotli@1.2.0
+-- gulp-bytediff@1.0.0
+-- gulp-clean-css@3.6.0
+-- gulp-compass@2.1.0
+-- gulp-debug@3.1.0
+-- gulp-filter@5.0.0
+-- gulp-gzip@1.4.0
+-- gulp-if@2.0.2
+-- gulp-jshint@2.0.4
+-- gulp-rename@1.2.2
+-- gulp-requirejs-optimize@1.2.0
+-- gulp-sourcemaps@2.6.0
+-- gulp-uglify@3.0.0
+-- gulp-util@3.0.8
+-- jshint@2.9.5
+-- jshint-stylish@2.2.1
+-- lodash.padend@4.6.1
+-- pretty-bytes@4.0.2
+-- promised-del@1.0.2
+-- slash@1.0.0
+-- terminal-table@0.0.12
-- uglify-es@3.0.24
```


