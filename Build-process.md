If you are planning to change the codebase of your `Fork`, you should know about the `build process`. Javascript and CSS files are build automatically for any new release, even during development process. This helps to keep your development environment as close to your production environment as possible.

There are many goals that will be achieved with automated builds:
- _Javascript_ files are combined to a _single_ file, that contains all required dependencies.
- _SCSS_ code is translated into _CSS_ and gets minified.
- Source maps are generated for _Javascript_ and _CSS_ files
- Pre-compressed _Gzip_ and _Brotli_ versions are generated (~80% reduction in file size)
- Images are converted into *.webp, or resized for different screen resolutions

#### Build requirements:
- [Node.js + npm](Node.js)
- [GraphicsMagick ](http://www.graphicsmagick.org/README.html#installation)
