The `bundleconfig.json` file can be consumed directly from Gulp or any other task runner that can read JSON. By doing that, there is no longer a requirement to use the BundlerMinfier.Core NuGet package from ASP.NET Core to make it work

Let's look at how to use the following `bundleconfig.json` file.

```json
[
  {
    "outputFileName": "wwwroot/css/site.min.css",
    "inputFiles": [ "wwwroot/css/site.css" ]
  },
  {
    "outputFileName": "wwwroot/js/site.min.js",
    "inputFiles": [ "wwwroot/js/site.js" ]
  }
]
```
Globbing patterns are supported for the `inputFiles` array just like it would be in `gulp.src()`.

The Gulpfile.js that performs the bundling and minification have to require the `bundleconfig.json` file and then use it in the various tasks. It could look like this:

```js
"use strict";

var gulp = require("gulp"),
    rimraf = require("rimraf"),
    concat = require("gulp-concat"),
    cssmin = require("gulp-cssmin"),
    uglify = require("gulp-uglify"),
    bundleconfig = require("./bundleconfig.json");

gulp.task("min", ["min:js", "min:css"]);
gulp.task("clean", ["clean:js", "clean:css"]);

gulp.task("min:js", function () {
    getBundles(".js").forEach(function (bundle) {
        gulp.src(bundle.inputFiles, { base: "." })
            .pipe(concat(bundle.outputFileName))
            .pipe(uglify())
            .pipe(gulp.dest("."));
    });
});

gulp.task("min:css", function () {
    getBundles(".css").forEach(function (bundle) {
        gulp.src(bundle.inputFiles, { base: "." })
            .pipe(concat(bundle.outputFileName))
            .pipe(cssmin())
            .pipe(gulp.dest("."));
    });
});

gulp.task("clean:js", function (cb) {
    getBundles(".js").forEach(function (bundle) {
        rimraf(bundle.outputFileName, cb);
    });
});

gulp.task("clean:css", function (cb) {
    getBundles(".css").forEach(function (bundle) {
        rimraf(bundle.outputFileName, cb);
    });
});

gulp.task("watch", function () {
    getBundles(".js").forEach(function (bundle) {
        gulp.watch(bundle.inputFiles, ["min:js"]);
    });

    getBundles(".css").forEach(function (bundle) {
        gulp.watch(bundle.inputFiles, ["min:css"]);
    });
});

function getBundles(extension) {
    return bundleconfig.filter(function (bundle) {
        return new RegExp(extension).test(bundle.outputFileName);
    });
}
```