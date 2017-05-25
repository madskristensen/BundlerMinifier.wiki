Welcome to the Bundler & Minifier wiki!

[![Build status](https://ci.appveyor.com/api/projects/status/ktn1qy982qsprwb5?svg=true)](https://ci.appveyor.com/project/madskristensen/bundlerminifier)
[![NuGet](https://img.shields.io/nuget/v/BundlerMinifier.Core.svg?style=flat)](https://www.nuget.org/packages/BundlerMinifier.Core/) 

The purpose of this project is to make it easier to concatenate (bundle) and minify CSS, JavaScript and HTML files without using a verbose toolchain.

## Usage
The Bundler & Minifier consists can be used in a variety of ways:

- [An extension for Visual Studio](#visual-studio)
- [Visual Studio Code integration](#visual-studio-code)
- [A command line interface (.NET Core)](#command-line-interface-net-core)
- [ASP.NET helpers](#aspnet-helpers)
- [Use from Gulp](Use-from-Gulp)

---

### Visual Studio
For Visual Studio 2015 users it is highly recommended to use the free [Bundler & Minifier extension](https://visualstudiogallery.msdn.microsoft.com/9ec27da7-e24b-4d56-8064-fd7e88ac1c40).

For more info on the Visual Studio extension, check out the [readme page](https://github.com/madskristensen/BundlerMinifier/blob/master/README.md).

---

### Visual Studio Code
To use this tool in Visual Studio Code, you first need to install it in `project.json`. See [Command Line Interface](#command-line-interface-net-core) for details.

When installation in `project.json` is done, you are ready to setup the tasks.

#### Setup tasks in tasks.json
If you haven't setup any tasks for your project yet, start by invoking the command bar by hitting F1. Then type tasks and select *Tasks: Configure Task Runner*

![Configure Task Runner](https://raw.githubusercontent.com/madskristensen/BundlerMinifier/master/art/wiki/vscode-configure-tasks.png)

This will create the `.vscode/tasks.json` file and you can add the following snippet:

```js
{
    "version": "0.1.0",
    "command": "dotnet",
    "options": {
        // Make sure this points to the directory containing project.json
        "cwd": "${workspaceRoot}/src/MyApp"
    },
    "isShellCommand": true,
    "showOutput": "always",
    "tasks": [
        {
            "taskName": "build",
            "problemMatcher": "$msCompile",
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

After configuring `tasks.json` you can now invoke the command bar (F1) and access the taks.

![VSCode Command bar](https://raw.githubusercontent.com/madskristensen/BundlerMinifier/master/art/wiki/vscode-command-bar.png)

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

---

### Command Line Interface (.NET Core)
The CLI tool must be installed into `project.json` in the `tools` object to make it available.

```js
"tools": {
  "BundlerMinifier.Core": "2.0.238"
}
```

For `.csproj`, add

```xml
<ItemGroup>
    <DotNetCliToolReference Include="BundlerMinifier.Core" Version="2.0.238" />
</ItemGroup>
```

Optionally register the `dotnet bundle` command now available as a *precompile* script in `project.json`:

```json
"scripts": {
  "precompile": [ "dotnet bundle" ]
}
```

The working directory must be the same location as where the `project.json` file is.

#### > `dotnet bundle`
This is the main function. Running `dotnet bundle` will automatically find the `bundleconfig.json` file if it exist in the working directory.

#### > `dotnet bundle clean`
Executing `dotnet bundle clean` will delete all output files from disk.

#### > `dotnet bundle watch`
To automatically run the bundler when input files change, call `dotnet bundle watch`. This will monitor any file changes to input files in the working directory and execute the bundler automatically.

#### > `dotnet bundle help`
Get help on how to use the CLI.

---

### ASP.NET Helpers
The `bundleconfig.json` file can be read at runtime by ASP.NET and automatically inject the needed `<script>` and `<link>` tags. Read more at [Unbundling scripts for debugging](https://github.com/madskristensen/BundlerMinifier/wiki/Unbundling-scripts-for-debugging)

#### ASP.NET Core TagHelper
This is planned and will be coming soon...