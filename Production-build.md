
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
