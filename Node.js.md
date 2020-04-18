![Node JS](http://i.imgur.com/V724gwj.png)

#### If you are not planning to change the codebase, you don´t have to read on.

***

*PATHFINDER* comes along with a simple, [*Gulp*](http://gulpjs.com) based, build process.
There are some predefined *Gulp* tasks that will help you:
- `default` task is designed for *"continuous development"* environment
- `production` task is designed for *"production deployment"* environment
- `images`task for image processing. It is also a sub-task which is triggered by `default` and `production`

> *Gulp* is a *NPM* module, therefore we need to install *Node.js* with *NPM* first.

**1. Install [Node.js](https://nodejs.org) ≥ `v12.16.0` with [NPM](https://www.npmjs.com)** ≥ `v6.13.4`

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

- `$ node -v` should show the current *Node.js* version
- `$ npm -v` should show the current *NPM* version
- `$ npm list --depth=0` will list all **local** module installations. The output should look something like this:

```
G:\webpages\pathfinder>npm list --depth=0
pathfinder-eve@2.0.0 G:\webpages\pathfinder
+-- ansi-colors@4.1.1
+-- fancy-log@1.3.3
+-- file-extension@4.0.5
+-- flat@5.0.0
+-- gulp@4.0.2
+-- gulp-autoprefixer@7.0.1
+-- gulp-brotli@2.0.2
+-- gulp-bytediff@1.0.0
+-- gulp-clean-css@4.3.0
+-- gulp-debug@4.0.0
+-- gulp-filter@6.0.0
+-- gulp-gzip@1.4.2
+-- gulp-if@3.0.0
+-- gulp-image-resize@0.13.1
+-- gulp-imagemin@7.1.0
+-- gulp-jshint@2.1.0
+-- gulp-rename@2.0.0
+-- gulp-requirejs-optimize@1.3.0
+-- gulp-sass@4.0.2
+-- gulp-sourcemaps@2.6.5
+-- gulp-uglify@3.0.2
+-- imagemin-webp@5.1.0
+-- jshint@2.11.0
+-- jshint-stylish@2.2.1
+-- lodash.padend@4.6.1
+-- node-notifier@6.0.0
+-- node-sass@4.13.1
+-- node-sass-asset-functions@0.1.0 extraneous
+-- pretty-bytes@5.3.0
+-- promised-del@1.0.2
+-- slash@3.0.0
+-- terminal-table@0.0.12
`-- uglify-es@3.3.9
```


