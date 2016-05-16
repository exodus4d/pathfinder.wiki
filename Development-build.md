#### Development build task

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
