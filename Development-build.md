**1. Run `default` *Gulp* task during development.**

```
$ npm run gulp default
```

This tasks watches for _Javascript/SCSS_ file changes and will...
 - ... clean temp `dist` folder (`./public/js/x.x.x`)
 - ... init file watcher for `./js/**/*.js` and `./scss/**/*.scss` file changes
 - ... run [jsHint](http://jshint.com/docs/) for all changed javascript files
 - ... copy **raw** javascript files from `./js` to `/public/js/[VERSION_TAG]/` folder
   - [VERSION_TAG] is your current _Pathfinder_ version. The default version is read from `app/pathfinder.ini` and should not be changed.
- ... build `./public/css/pathfinder.css`

> **Hint:** `npm run gulp` runs a "script" named "gulp" (this is defined in the "scripts" section in the `package.json`). This ensures that your **local** gulp installation is used (`node_modules/.bin/gulp`). If you already have a **global** installation of *Gulp*, it is not used. 

***

**More examples [advanced]:**

`$ npm run gulp default -- --jsUglify=true --gzip=true` - Change defaults: uglify raw Js files, create Gzip files

`$ npm run gulp default -- --jsSourcemaps=true --brotli=true` - Change defaults: create Js sourcemap files, create Brotli files

You can combine all option flags, listed on the `help` task, in order to overwrite the default settings. This can be helpful when testing multiple output combinations. 
