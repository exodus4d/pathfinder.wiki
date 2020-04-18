<p align="center">
  <img width="228" height="140" src="https://i.imgur.com/9ApZtC4.png"/>
</p>

***

There are **3** prebuild main [GulpJs](http://gulpjs.com/) tasks available in _Pathfinder_:

1. `$ npm run gulp help` - Shows additional configuration options for the other 2 tasks.
2. `$ npm run gulp default` - Is used during development (working with raw/unchanged JS files).
3. `$ npm run gulp production` - Builds/concats/uglifies/compress raw JS/SCSS files for productive use.

The `default` and `production` task can be configured with parameters to give you more control over the final output files.

***

**Example:**

`$ npm run gulp help` shows something like:

![Gulp "help" task](https://i.imgur.com/7Oei75F.png)

***

You can see a brief summary about the main configuration flags for the task you are currently running E.g.:

![Gulp config summary](https://i.imgur.com/YwJBcNs.png)
