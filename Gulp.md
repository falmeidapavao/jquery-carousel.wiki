Added gulp file with the following tasks:

clean - this task will remove all files from the dist folder
styles - compiles all SCSS files, minifies and adds source maps
scripts - compiles all ES6 JavaScript files using Babel, uglifies and adds source maps
watch - watches all source files for changes, and invokes the corresponding compilers
When using the watch task, it uses browserSync, which is a package that enables a lite server on localhost:3000, and every source change is reflected in the browser without need to refresh.

Also added a yarn.lock due to using yarn as package manager, since it has some advantages over npm. To run any script with yarn, just do yarn build or yarn watch.
yarn should be installed globally through npm i -g yarn.