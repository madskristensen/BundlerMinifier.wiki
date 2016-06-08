Welcome to the BundlerMinifier wiki!

Documentation on [bundleconfig.json](bundleconfig.json-specs)

## Usage
The Bundler & Minifier consists can be used in a variety of ways:

- An extension for Visual Studio
- Visual Studio Code integration
- A command line interface

### Visual Studio
The Visual Studio extension automates the usage of 

### Visual Studio Code
To use this tool in Visual Studio Code, you first need to install it in `project.json`. See [Command Line Interface](#command-line-interface-net-core) for details.

When installation in `project.json` is done, you are ready to setup the tasks.

#### Setup tasks in tasks.json


```json
{
    "version": "0.1.0",
    "command": "dotnet",
    "options": {
        // Make sure this points to the directory containing project.json
        "cwd": "${workspaceRoot}/src/bundlertest"
    },
    "isShellCommand": true,
    "showOutput": "always",
    "tasks": [
        {
            "taskName": "build",
            "isBuildCommand": true
        },
        {
            "taskName": "bundle"
        },
        {
            "taskName": "clean",
            "args": [ "bundle", "clean" ],
            "suppressTaskName": true
        },
        {
            "taskName": "watch",
            "args": [ "bundle", "watch" ],
            "suppressTaskName": true,
            "isWatching": true
        }
    ]
}
```

Running the `bundle` task will produce output like this:

```cmd
Running with configuration from c:\Users\name\Projects\MyApp\src\MyApp\bundleconfig.json
Processing wwwroot/css/site.min.css
  Bundled
  Minified
Processing wwwroot/js/site.min.js
  Bundled
  Minified
```

### Command Line Interface (.NET Core)
The CLI tool must be installed into `project.json` to make it available.

```json
"tools": {
  "BundlerMinifier.Core": {
    "version": "2.*",
    "imports": [
      "portable-net45+win8+dnxcore50",
      "portable-net40+sl5+win8+wp8+wpa81"
    ]
  }
}
```

#### dotnet bundle

#### dotnet bundle clean

#### dotnet bundle watch

### ASP.NET Helpers

* [Unbundling scripts for debugging](https://github.com/madskristensen/BundlerMinifier/wiki/Unbundling-scripts-for-debugging)