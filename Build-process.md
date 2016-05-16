If you are planning to change the codebase of your `Fork`, you should know about the `build process`. Javascript and CSS files are build automatically for any new release, even during development process. This helps to keep your development environment as close to your production environment as possible.

There are many goals that will be achieved with automated builds:
- All \*.js files are combined to a **single** file, containing all required dependencies. This helps to reduce HTTP requests for any single file.
- The build \*.js files will be *uglyfied* and *minimized* (> 200% reduction in file size)
- `Source maps` are generated automatically for each build \.js file
- *SCSS* code is transfered into *CSS* and will be minified as well

***

#### CSS generation
If you are planning to change/edit any *CSS* styles, you need to install [Compass](http://compass-style.org/),
in order to build the single \*.css file out of the **raw** \*.scss source files.

**1. [Ruby install](https://www.ruby-lang.org/en/)**

**2. [Compass install](http://compass-style.org/install/)**

**3. Start *Compass* file watcher for \*.scss changes in project `root` (see [config.rb](https://github.com/exodus4d/pathfinder/blob/master/config.rb))**
  ```
  $ compass watch
  ```
> This will watch all \*.scss files for changes and generate a compressed \*.css file (./public/css/pathfinder.css).
Don´t worry about `cache busting`. Your current version `tag` will be added to the final path (e.g. ./public/css/pathfinder.css?v.0.0.10)