 ![Gulp JS](http://i.imgur.com/xHEq2Zv.png)

> **Hint:** Since _Pathfinder_ `v1.2.4`, the Gulp build process changed and **[GulpJs v4.0 (beta)](https://github.com/gulpjs/gulp/blob/4.0/docs/API.md)** is now the required version! (Read this for more information [#510](https://github.com/exodus4d/pathfinder/issues/510))

***

There are **3** prebuild main [GulpJs](http://gulpjs.com/) tasks available in _Pathfinder_:

1. `$ npm run gulp help` - Shows additional configuration options for the other 2 tasks.
2. `$ npm run gulp default` - Is used during development (working with raw/unchanged JS files).
3. `$ npm run gulp production` - Builds/concats/uglifies/compress raw JS/SCSS files for productive use.

The `default` and `production` task can be configured with parameters to give you more control over the final output files.

***

**Example:**

`$ npm run gulp help` shows something like:

![Gulp "help" task](http://i.imgur.com/UjrtqPV.png)

***

You can see a brief summary about the main configuration flags for the task you are currently running E.g.:

![Gulp config summary](http://i.imgur.com/N3Aj83D.png)
