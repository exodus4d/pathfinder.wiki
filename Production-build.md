**1. Run *Gulp* task `production` with your version `tag` as param.**

  ```
  $ npm run gulp production -- --tag="v1.0.0"
  ```

 This task will...
 - ... clean `dist` folder (./public/js/[VERSION_TAG]/)
 - ... run [jsHint](http://jshint.com/docs)
 - ... run [requireJs Optimizer](http://requirejs.org/docs/optimization.html) (see [build.js](https://github.com/exodus4d/pathfinder/blob/master/build.js))
    - minify \*.js files
    - uglyfy \*.js files
    - combine \*.js dependencies
    - generate \.js `source maps`
    - copy build files `/js/*.js` to `/public/js/[VERSION_TAG]/` folder for production deployment
 
> The `production` task may take some seconds (30+ seconds)!
As a result, you should have all generated \*.js files ready for deployment in the `dist` folder.
The unique version `tag` in this path should ensure that `cache busting` is working correct.
