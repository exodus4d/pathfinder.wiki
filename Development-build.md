**1. Run `default` *Gulp* task with your version `tag` as param.**

  ```
  $ npm run gulp default -- --tag="v1.2.1"
  ```

This tasks watches for javascript file changes and will...
 - ... clean `dist` folder (./public/js/x.x.x)
 - ... init file watcher for \*.js changes
 - ... run [jsHint](http://jshint.com/docs/) for all changed javascript files
 - ... copy **raw** javascript files from `/js/*.js` to `/public/js/[VERSION_TAG]/` folder

> **Hint:** `npm run gulp` runs a "script" named "gulp" (this is defined in the "scripts" section in the `package.json`). This ensures that your **local** gulp installation is used (`node_modules/.bin/gulp`). If you already have a **global** installation of *Gulp*, it is not used. 


 ![Gulp JS](http://i.imgur.com/xHEq2Zv.png)