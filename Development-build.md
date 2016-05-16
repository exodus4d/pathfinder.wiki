**1. Run `default` *Gulp* task with your version `tag` as param.**

  ```
  $ gulp default --tag v0.0.10
  ```

This tasks watches for javascript file changes and will...
 - ... clean `dist` folder (./public/js/x.x.x)
 - ... init file watcher for \*.js changes
 - ... run [jsHint](http://jshint.com/docs/) for all changed javascript files
 - ... copy **raw** javascript files from `/js/*.js` to `/public/js/[VERSION_TAG]/` folder
