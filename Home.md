Welcome to the BundlerMinifier wiki!

Documentation on [bundleconfig.json Format](bundleconfig.json)

## Usage
The Bundler & Minifier consists of 2 separate parts:

- An extension for Visual Studio
- A command line interface

### Visual Studio
The Visual Studio extension automates the usage of 

### Visual Studio Code
* [Setup tasks](https://github.com/madskristensen/BundlerMinifier/wiki/vscode/setup-tasks)

### Command Line Interface (.NET Core)
The CLI tool must be installed into `project.json` to make it available.

```json
"tools": {
    "BundlerMinifier.Core": {
      "version": "2.0.208",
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