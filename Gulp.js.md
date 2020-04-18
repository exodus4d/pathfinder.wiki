<p align="center">
  <img width="228" height="140" src="https://i.imgur.com/9ApZtC4.png"/>
</p>

***

There are **3** prebuild main [_Gulp.js_](http://gulpjs.com/) tasks available in _Pathfinder_:

- `$ npm run gulp help` - Shows additional configuration options for the other 2 tasks.
- `$ npm run gulp default` - Is used during development (working with raw/unchanged JS files).
- `$ npm run gulp production` - Builds/concats/uglifies/compress raw JS/SCSS files for productive use.

The `default` and `production` task can be configured with parameters to give you more control over the final output files.

***

### gulp help:

`$ npm run gulp help` shows something like:

![Gulp "help" task](https://i.imgur.com/7Oei75F.png)

You can see a brief summary about the main configuration flags for the task you are currently running E.g.:

![Gulp config summary](https://i.imgur.com/YwJBcNs.png)

***

### gulp default:
**Run `default` *Gulp* task during development.**

```
$ npm run gulp default
```

This tasks watches for _Javascript/SCSS_ file changes and will…
- … clean `dist` folders `./public/[js|css|img]/[VERSION_TAG]`
- … init file watcher for `./js/**/*.js`, `./scss/**/*.scss` and `./img/**/*.*` file changes
- … run [JSHint](https://jshint.com/docs) for all changed javascript files
- … copy **raw** javascript files from `./js` to `/public/js/[VERSION_TAG]/` folder
- … build `./public/css/[VERSION_TAG]/*.css`
- … generate `./public/img/[VERSION_TAG]/**/*.*`

`[VERSION_TAG]` is your _Pathfinder_ version. The current version is read from `app/pathfinder.ini` and should not be changed.

> **Hint:** `npm run gulp` runs a 'script' named 'gulp' (this is defined in the 'scripts' section in the `package.json`). This ensures that your **local** gulp installation is used (`node_modules/.bin/gulp`). If you already have a **global** installation of *Gulp*, it is not used. 

***

### gulp production:
**Run `production` _Gulp_ task.**

```
$ npm run gulp production
```

This task will…
- … clean `dist` folders `./public/[js|css|img]/[VERSION_TAG]`
- … run [jsHint](http://jshint.com/docs)
- … run _RequireJs_ optimizer ([gulp-requirejs-optimize](https://github.com/jlouns/gulp-requirejs-optimize))
   - concat Js files into modules
- … uglify Js files ([uglify-es](https://www.npmjs.com/package/uglify-es))
- … generate Js sourcemaps ([gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps))
- … generate Gzip versions for build Css/Js files ([gulp-gzip](https://www.npmjs.com/package/gulp-gzip))
- … generate Brotli versions for build Css/Js files ([gulp-brotli](https://www.npmjs.com/package/gulp-brotli))
- … copy build files `./js/**/*.js` to `public/js/[VERSION_TAG]/` folder for production deployment
   - [VERSION_TAG] is your current _Pathfinder_ version. The default version is read from `app/pathfinder.ini` and should not be changed.
- … build `./public/css/pathfinder.css`
 
> The `production` task may take some seconds (30+ seconds)!
As a result, you should have all generated \*.js files ready for deployment in the `dist` folder.
The unique version `tag` in this path should ensure that "cache busting" is working correct.

***

### More examples [advanced]:

`$ npm run gulp default -- --jsUglify=true --gzip=true` - Change defaults: uglify raw Js files, create Gzip files

`$ npm run gulp default -- --jsSourcemaps=true --brotli=true` - Change defaults: create Js sourcemap files, create Brotli files

You can combine all option flags, listed on the [help](#gulp-help) task, in order to overwrite the default settings. This can be helpful when testing multiple output combinations. 
