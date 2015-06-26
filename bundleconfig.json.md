The bundleconfig.json file is a collection of bundles. Multiple config files can be placed anywhere in the project directory structure.

    [
      { },  // Bundle 1
      { },  // Bundle 2, etc...
    ]

### outputFileName

    [
      {
        "outputFileName": "...",
      }
    ]

The name of the bundle file to ouput. This can contain a relative path from the bundleconfig.json file.

### inputFiles

    [
      {
        "inputFiles": [ 
          "...",
          "...",
        ],
      }
    ]

A collection of files to bundle together. These are relative paths to the bundleconfig.json.

### minify

    [
      {
        "minify": { }
      }
    ]

Minification options for the output type.

### includeInProject

    [
      {
        "includeInProject": true/false
      }
    ]

If the generated output files should be added to the Visual Studio project or not.

### sourceMaps

    [
      {
        "sourceMaps": true/false
      }
    ]

If source maps should be generated for the bundled file.