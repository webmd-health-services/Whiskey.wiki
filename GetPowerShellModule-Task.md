# Overview

The `GetPowerShellModule` task downloads a PowerShell module and saves it into a `PSModules` directory in the build root. Use the `Name` property to specify the name of the module to download. By default, it downloads the most recent version of the module. Use the `Version` property to download a specific version.

The module is downloaded from any of the repositories that are configured on the current machine. Those repositories must be trusted and initialized, otherwise the module will fail to download. If a module is found in multiple repositories, the task chooses the first one.

This task causes the `PackageManagement` and `PowerShellGet` modules to get installed in a `PSModules` directory in the build root.


# Properties

* `Name` (*mandatory*): the name of the module to download.
* `Version`: the version number to download. The default behavior is to download the latest version. Wildcards allowed, e.g. use `2.*` to pin to major version `2`. When the `AllowPrerelease` flag is `true`, this version is matched against the full version with prerelease metadata.
* `AllowPrerelease`: a flag indicating whether or not to allow prerelease versions. If `true`, the task will install the latest prerelease version. If `false`, the task will ignore any prerelease versions of the module. When this is `true`, the `Version` property will match against the full version with prerelease metadata.
* `Import`: by default, modules downloaded by this task are *not* imported. If you want the module imported into the current build, set this to `true`.
* `Path`: the path where the module should be saved. By default, it is in a `PSModules` directory in the task's working directory (which by default is the directory of your whiskey.yml file; you can customize the working directory of a task with the [WorkingDirectory common task property](Common-Task-Properties#workingdirectory)).

The `AllowPrerelease`, `Import`, and `Path` parameters were added in Whiskey 0.44.0.

# Examples

## Example 1

```yaml
Build:
- GetPowerShellModule:
    Name: Whiskey
```

This example demonstrates how to download the latest version of a PowerShell module. In this case, the latest version of Whiskey is downloaded and saved into the `.\Modules` directory in your build root.


## Example 2

```yaml
Build:
- GetPowerShellModule:
    Name: Whiskey
    Version: "0.14.*"
```

This example demonstrates how to pin to a specific version of a module. In this case, the latest `0.14.x` version will be downloaded. When version 0.15.0 comes out, you'll still download the latest `0.14.x` version.

## Example 3

```yaml
Build:
- GetPowerShellModule:
    Name: Whiskey
    AllowPrerelease: true
```

This example demonstrates how to use a prerelease version of a module. In this example, the latest prerelease version is used.

## Example 4

```yaml
Build:
- GetPowerShellModule:
    Name: Whiskey
    AllowPrerelease: true
    Version: "0.44.*"
```

This example demonstrates how to use a prerelease version of a specific version of a module. In this example, the latest prerelease version whose version number matches the "0.44.*" wildcard is used.

## Example 5

```yaml
Build:
- GetPowerShellModule:
    Name: Whiskey
    Path: Tools
```

This example demonstrates how to customize the directory in which modules are installed (by default, modules are saved to a `PSModules` directory in the current working directory). In this example, the latest version of Whiskey is downloaded and saved into the `Tools` directory, e.g. `Tools\Whiskey`.

## Example 6

```yaml
Build:
- GetPowerShellModule:
    Name: WhiskeyTasks
    Import: true
```

This example demonstrates how to import the downloaded module after downloading and saving it. This is useful if the module contains Whiskey tasks.