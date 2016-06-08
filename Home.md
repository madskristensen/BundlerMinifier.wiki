Welcome to the BundlerMinifier wiki!

Documentation on [bundleconfig.json Format](bundleconfig.json)

## Usage
The Bundler & Minifier consists of 2 separate parts:

- An extension for Visual Studio
- A command line interface

### Visual Studio
The Visual Studio extension automates the usage of 

### Visual Studio Code
To use this tool in Visual Studio Code, you first need to install it in `project.json` under the `tools` section:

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

This will make the `dotnet bundle` commands available on the command line. See more at [Command Line Interface](#commandlineinterface)

#### Setup tasks in tasks.json


```json
{
    "version": "0.1.0",
    "command": "dotnet",
    "options": {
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