<p align="center">
  <img width="228" height="140" src="https://i.imgur.com/9ApZtC4.png"/>
</p>

***

There are **3** main [_Gulp.js_](http://gulpjs.com/) tasks defined in [gulpfile.js](https://github.com/exodus4d/pathfinder/blob/62dc991760e3d0bfde078affde20a3fcc6ed2360/gulpfile.js#L1135-L1195):

- `$ npm run gulp help` - Shows additional configuration options for the other 2 tasks.
- `$ npm run gulp default` - Is used during development (working with raw/unchanged JS files).
- `$ npm run gulp production` - Builds/concats/uglifies/compress raw JS/SCSS files for deployment.

The `default` and `production` task can be configured with parameters to give you more control over the final output files.

> **Important:** Build tasks will also generate/optimize images from `./img` folder and save the generated images in `./public/img/[VERSION_TAG]/` dir. Therefore you need to install [_GraphicsMagick_](http://www.graphicsmagick.org/).
***

### gulp help:
Run `help` _Gulp_ task.

```
$ npm run gulp help
```

![Gulp "help" task](https://i.imgur.com/7Oei75F.png)

You can see a brief summary about the main configuration flags for the task you are currently running E.g.:

![Gulp config summary](https://i.imgur.com/YwJBcNs.png)

***

### gulp default:
Run `default` _Gulp_ task during development.

```
$ npm run gulp default
```

This tasks watches for JS/SCSS/image file changes and will…
- … clean dist folders `./public/[js|css|img]/[VERSION_TAG]`
- … init file watcher for `./js/**/*.js`, `./scss/**/*.scss` and `./img/**/*.*` file changes
- … run [JSHint](https://jshint.com/docs)
- … copy **raw** JS files to `./public/js/[VERSION_TAG]/**/*.js`
- … build `./public/css/[VERSION_TAG]/*.css`
- … generate `./public/img/[VERSION_TAG]/**/*.*`

`[VERSION_TAG]` is your _Pathfinder_ version. The current version is read from `app/pathfinder.ini` and should not be changed.

> **Hint:** `npm run gulp` runs a 'script' named 'gulp' (this is defined in the 'scripts' section in the `package.json`). This ensures that your **local** gulp installation is used (`node_modules/.bin/gulp`). If you already have a **global** installation of *Gulp*, it is not used. 

***

### gulp production:
Run `production` _Gulp_ task.

```
$ npm run gulp production
```

This task will…
- … clean dist folders `./public/[js|css|img]/[VERSION_TAG]`
- … run [JSHint](https://jshint.com/docs)
- … run _RequireJs_ optimizer (concat JS files into modules) ([gulp-requirejs-optimize](https://github.com/jlouns/gulp-requirejs-optimize))
- … uglify JS files ([uglify-es](https://www.npmjs.com/package/uglify-es))
- … generate JS sourcemaps ([gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps))
- … generate _Gzip_ versions for build CSS/JS files ([gulp-gzip](https://www.npmjs.com/package/gulp-gzip))
- … generate _Brotli_ versions for build CSS/JS files ([gulp-brotli](https://www.npmjs.com/package/gulp-brotli))
- … copy JS files to `./public/js/[VERSION_TAG]/**/*.js`
- … build `./public/css/[VERSION_TAG]/*.css`
- … generate `./public/img/[VERSION_TAG]/**/*.*`
 
> The `production` task may take some seconds (30+ seconds)!
As a result, you should have all generated files ready for deployment in the `./public` folder.
The unique `[VERSION_TAG]` dir in dist path ensures "cache busting" is working correct.

![final output - gulp production](https://i.imgur.com/5n64ZnG.png)

***

### More examples [advanced]:

Change defaults: uglify raw Js files, create Gzip files
```
$ npm run gulp default -- --jsUglify=true --gzip=true
```

Change defaults: create Js sourcemap files, create Brotli files
```
$ npm run gulp default -- --jsSourcemaps=true --brotli=true
```

You can combine all option flags, listed on the [help](#gulp-help) task, in order to overwrite the default settings. This can be helpful when testing multiple output combinations. 
