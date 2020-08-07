
# Overview

The PowerShell task runs PowerShell scripts or inline script blocks. You may specify the scripts to run via the `Path` property or the script block to run with the `ScriptBlock` property. Script paths passed to the `Path` property must be relative to the whiskey.yml file.

Pass arguments with the `Argument` property, which is a hash table of parameter names and values. PowerShell tasks are run in new, background processes.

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

* `Path` (*mandatory*): the paths to the PowerShell scripts to run. Paths must be relative to the  whiskey.yml file. Script arguments are not supported.
* `ScriptBlock` (*mandatory*): an inline block of PowerShell code to run.
* `Argument`: a hash table of name/value pairs that are passed to your script as arguments. The hash table is actually splatted when passed to your script.

# Examples

## Example 1

```yaml
Build:
- PowerShell:
    Path: init.ps1
    Argument:
        Environment: "Dev"
        Verbose: true
```

Demonstrates how to run a PowerShell script during your build. In this case, Whiskey will run `.\init.ps1 -Environment "Dev" -Verbose`.

## Example 2

```yaml
Build:
- PowerShell:
    ExceptDuring: Clean
    Path: init.ps1
    Argument:
        Environment: "Dev"
        Verbose: true
```

Demonstrates how to run a PowerShell script except when it is cleaning. If you have a script you want to use to initialize your build environment, it should run during the build and initialize modes. Set the `ExceptDuring` property to `Clean` to make that happen.

## Example 3

```yaml
Build:
- PowerShell:
    OnlyDuring: Clean
    Path: clean.ps1
```

Demonstrates how to run a PowerShell script only when running in clean mode.

## Example 4

```yaml
Build:
- PowerShell:
    ScriptBlock: |
        param(
            $Message
        )

        $InformationPreference = 'Continue'
        Write-Information $Message

    Argument:
        Message: Running a PowerShell task with an inline script block.
```

Demonstrates how to run an inline block of code with the PowerShell task.
