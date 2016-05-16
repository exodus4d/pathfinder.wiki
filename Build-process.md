If you are planning to change the codebase of your `Fork`, you should know about the `build process`. Javascript and CSS files are build automatically for any new release, even during development process. This helps to keep your development environment as close to your production environment as possible.

There are many goals that will be achieved with automated builds:
- All \*.js files are combined to a **single** file, containing all required dependencies. This helps to reduce HTTP requests for any single file.
- The build \*.js files will be *uglyfied* and *minimized* (> 200% reduction in file size)
- `Source maps` are generated automatically for each build \.js file
- *SCSS* code is transfered into *CSS* and will be minified as well

***

#### Development Environment
*PATHFINDER* comes along with a simple, [*Gulp*](http://gulpjs.com) based, build process.
There are two predefined *Gulp* tasks that will help you:
- `default` task is designed for *"continuous development"* scenario
- `production` task is designed for *"production deployment"* scenario

> If you are **not** planning to change the codebase, you don´t have to do the following steps!

**1. Install [Node.js](https://nodejs.org) `>=v4.4.4` with [npm](https://www.npmjs.com)** `>=v2.15.1`

**2. Install all required `node_modules` for from `package.json`**
  ```
  $ npm install
  ```
**3. Run `default` *Gulp* task with your version `tag` as param.**

  ```
  $ gulp default --tag v0.0.10
  ```

This tasks watches for javascript file changes and will...
 - ... clean `dist` folder (./public/js/x.x.x)
 - ... init file watcher for \*.js changes
 - ... run [jsHint](http://jshint.com/docs/) for all changed javascript files
 - ... copy **raw** javascript files from `/js/*.js` to `/public/js/[VERSION_TAG]/` folder

***

#### Production Environment
**1. Install all required dependencies (check "Development Environment" steps )**

**2. Run *Gulp* task `production` with your version `tag` as param.**

  ```
  $ gulp production --tag v0.0.10
  ```

 It will do:
 - clean `dist` folder (./public/js/[VERSION_TAG]/)
 - running [jsHint](http://jshint.com/docs)
 - running [requireJs Optimizer](http://requirejs.org/docs/optimization.html) (see [build.js](https://github.com/exodus4d/pathfinder/blob/master/build.js))
    - minify \*.js files
    - uglyfy \*.js files
    - combine \*.js dependencies
    - generate \.js `source maps`
    - copying **compressed** `/js/*.js` to `/public/js/[VERSION_TAG]/` folder for production deployment
 
> The `production` task may take some seconds (30+ seconds)!
As a result, you should have all generated \*.js files ready for deployment in the `dist` folder.
The unique version `tag` in this path should ensure that `cache busting` is working correct.

***

#### CSS generation
If you are planning to change/edit any *CSS* styles, you need to install [Compass](http://compass-style.org/),
in order to build the single \*.css file out of the **raw** \*.scss source files.

**1. [Ruby install](https://www.ruby-lang.org/en/)**

**2. [Compass install](http://compass-style.org/install/)**

**3. Start *Compass* file watcher for \*.scss changes in project `root` (see [config.rb](https://github.com/exodus4d/pathfinder/blob/master/config.rb))**
  ```
  $ compass watch
  ```
> This will watch all \*.scss files for changes and generate a compressed \*.css file (./public/css/pathfinder.css).
Don´t worry about `cache busting`. Your current version `tag` will be added to the final path (e.g. ./public/css/pathfinder.css?v.0.0.10)