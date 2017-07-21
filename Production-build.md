**Run `production` *Gulp* task.**

```
$ npm run gulp production
```

This task will...
 - ... clean `dist` folder (`./public/js/[VERSION_TAG]`)
 - ... run [jsHint](http://jshint.com/docs)
 - ... run _RequireJs_ optimizer ([gulp-requirejs-optimize](https://github.com/jlouns/gulp-requirejs-optimize))
   - concat Js files into modules
- ... uglify Js files ([uglify-es](https://www.npmjs.com/package/uglify-es))
- ... generate Js sourcemaps ([gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps))
- ... generate Gzip versions for build Css/Js files ([gulp-gzip](https://www.npmjs.com/package/gulp-gzip))
- ... generate Brotli versions for build Css/Js files ([gulp-brotli](https://www.npmjs.com/package/gulp-brotli))
- ... copy build files `./js/**/*.js` to `public/js/[VERSION_TAG]/` folder for production deployment
   - [VERSION_TAG] is your current _Pathfinder_ version. The default version is read from `app/pathfinder.ini` and should not be changed.
- ... build `./public/css/pathfinder.css`
 
> The `production` task may take some seconds (30+ seconds)!
As a result, you should have all generated \*.js files ready for deployment in the `dist` folder.
The unique version `tag` in this path should ensure that "cache busting" is working correct.

***

**Example final output:**

![Production example output](http://i.imgur.com/r8GL8Rx.png)
