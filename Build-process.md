If you are planning to change the codebase of your `Fork`, you should know about the `build process`. Javascript and CSS files are build automatically for any new release, even during development process. This helps to keep your development environment as close to your production environment as possible.

There are many goals that will be achieved with automated builds:
- All \*.js files are combined to a **single** file, containing all required dependencies. This helps to reduce HTTP requests for any single file.
- The build \*.js files will be *uglyfied* and *minimized* (~80% reduction in file size)
- `Source maps` are generated automatically for each build \.js file
- *SCSS* code is translated into *CSS* and will be minified as well
- Images are converted into *.webp, or resized for different screen resolutions
