
# Overview

The PowerShell task runs PowerShell code and scripts. Pass the PowerShell to execute to the `ScriptBlock` property. The task will write that PowerShell code to a .ps1 file then execute that .ps1 file. To run an existing script, pass the path to it to the `Path` parameter and any arguments with the `Argument` property, which is a hash table of parameter names and values. 

All PowerShell is run in a new, background process so any changes made to process-level state (e.g. environment variables) is lost.

The PowerShell task runs your script/script block in *all* build modes: during builds, during initialization, and during clean. If you want your PowerShell code to only run in one mode, use the `OnlyDuring` property to specify the mode you want it to run in or the `ExceptDuring` property to specify the run mode you don't want it to run in.

The PowerShell task will fail a build if the PowerShell code it runs returns a non-zero exit code or sets the `$?` variable to `$false`.

To receive the current build context as a parameter to your PowerShell script or script block, add a `$TaskContext` parameter, e.g.

```powershell
param(
    [object]$TaskContext
)
```

This is *not* recommended.


# Properties

#### You must specify only one of `Path` or `ScriptBlock`

* `ScriptBlock` (*default*; *mandatory* unless `Path` is used): an inline block of PowerShell code to run.
* `Path` (*mandatory* unless `ScriptBlock` is used): the paths to the PowerShell scripts to run. Paths must be relative to the  whiskey.yml file. Script arguments are not supported.
* `Argument`: a hash table of name/value pairs that are passed to your script as arguments. The hash table is actually splatted when passed to your script.

# Examples

## Example 1

```yaml
Build:
- PowerShell: Copy-Item -Path 'source' -Destination 'destination'
```

Demonstrates that the PowerShell task's default property is `ScriptBlock` so you can use a simplified syntax if you just want to run some raw PowerShell. 

## Example 2

```yaml
- PowerShell: |
    Copy-Item -Path 'source' -Destination 'destination'
    Copy-Item -Path 'source2' -Destination 'destination2
```

Demonstrates that the PowerShell task's simplified PowerShell syntax works with YAML multi-line strings.

## Example 3

```yaml
Build:
- PowerShell:
    Path: init.ps1
    Argument:
        Environment: "Dev"
        Verbose: true
```

Demonstrates how to run a PowerShell script during your build. In this case, Whiskey will run `.\init.ps1 -Environment "Dev" -Verbose`.

## Example 4

```yaml
Build:
- PowerShell: init.ps1 -Environment 'Dev' -Verbose
  ExceptDuring: Clean
```

Demonstrates how to use the PowerShell task's simplified syntax along with specifying global properties.

Note that when you use this task style syntax, you the task name ***must*** be the first item in the YAML task map.

