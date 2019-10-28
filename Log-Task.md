# Overview

The `Log` task logs messages to Whiskey's output. Pass the message to log to the `Message` property. By default, Whiskey logs at the `Info` level. Other levels include `Error`, `Warning`, `Verbose`, and `Debug`. Pass the level of your message to the `Level` parameter. Messages will be prefixed with the duration of the build and the `Log` task's name:

    [00:00:05.34]  [Log]  My log message.

The log levels correspond to PowerShell's different output streams and the task uses PowerShell's equivalent `Write` cmdlets. Whether or not a message will be visible depends on each `Write` cmdlets preference value attribute.

| Level | Cmdlet Name | Preference Variable | Default Value |
|-------|-------------|---------------------|---------------|
| Error | Write-Error | ErrorActionPreference | Continue |
| Warning | Write-Warning | WarningPreference | Continue |
| Info | Write-Information | InformationPreference | Continue* |
| Verbose | Write-Verbose | VerbosePreference | SilentlyContinue |
| Debug | Write-Debug | DebugPreference | SilentlyContinue |

\* PowerShell's default `InformationPreference` is `SilentlyContinue`, but Whiskey sets it to `Continue` during a build.

By default all error, warning, and info messages will be visible to the user. 

Verbose messages can be seen by setting the global `VerbosePreference` variable to `Continue`, by setting the `Verbose` property to `true`, or by passing `-Verbose` to your build script (i.e. the script that calls `Invoke-WhiskeyBuild`). Debug messages can be seen by setting the global `DebugPreference` variable to `Continue`.

```powershell
# Enable verbose and debug
$VerbosePreference = 'Continue'
$DebugPreference = 'Continue'
.\build.ps1

# Another way to enable verbose output
.\build.ps1 -Verbose
```

# Properties

* `Message` (*mandatory*): the message to log.
* `Level`: the level at which to log. The default is `Info`. Other levels are `Error`, `Warning`, `Verbose`, and `Debug`. Writing at the error level will *not* fail your build unless you also set the `ErrorAction` property to `Stop`.
* `ErrorAction`: the error action preference to use while running the task. If you want the build to stop when you log the error, set this property to `Stop`. 
* `Verbose`: set to `true` to see the message in your output (by default, PowerShell doesn't show verbose output). Only applicable when `Level` is set to `Verbose`.

# Examples

## Example 1

```yaml
Build:
- Log:
    Message: USERNAME: $(UserName)
```

Demonstrate how to log the current user account's username at the default level, `Info`. The output will look something like this:

    [00:00:06.34]  [Log]  USERNAME: appveyor

## Example 2

```yaml
Build:
- Log:
    Level: Error
    Message: Something bad happened!
```

Demonstrates how to log an error. Logging an error will *not* stop the build. You'll see output like this:

    Something bad happened!
      at Write-WhiskeyInfo<End>, C:\Build\Whiskey\Whiskey\Functions\Write-WhiskeyInfo.ps1: line 135
      at Write-WhiskeyLog, C:\Build\Whiskey\Whiskey\Tasks\Log.ps1: line 45
      at Invoke-WhiskeyTask, C:\Build\Whiskey\Whiskey\Functions\Invoke-WhiskeyTask.ps1: line 242
      at <ScriptBlock>, <No file>: line 1
        + CategoryInfo          : NotSpecified: (:) [Write-Error], WriteErrorException
        + FullyQualifiedErrorId : Microsoft.PowerShell.Commands.WriteErrorException,Write-WhiskeyInfo

## Example 3

```yaml
Build:
- Log:
    Level: Error
    Message: FAIL THE BUILD!
    ErrorAction: Stop
```

Demonstrates how to write an error that immediately terminates and fails the build by setting the `ErrorAction` to `Stop`.

## Example 4

```yaml
Build:
- Log:
    Level: Warning
    Message: This is strange...
```

Demonstrates how to log a warning message.

## Example 5

```yaml
Build:
- Log:
    Level: Verbose
    Message: Here's some extra information you might find useful.
```

Demonstrates how to log a verbose message. Verbose messages aren't shown by default. In order to see this message, you need to set the `VerbosePreference` to `Continue` either by updating your build script/tool, or using the `-Verbose` switch on your build script:

```powershell
$VerbosePreference = 'Continue'
.\build.ps1

# or
.\build.ps1 -Verbose
```

## Example 6

```yaml
Build:
- Log:
    Level: Verbose
    Message: Here's some extra information you might find useful.
    Verbose: true
```

Demonstrates how to show a specific verbose message without enabling all verbose messages by setting the `Verbose` property to `true`.

## Example 7

```yaml
Build:
- Log:
    Level: Debug
    Message: Here's some really detailed information usually only relevant to the task developer.
```

Demonstrates how to log a debug message. By default, debug messages are not visible. To make them visible, you have to set the `DebugPreference` preference to `Continue` in your build script/tool before calling your build script:

```powershell
$DebugPreference = 'Continue'
.\build.ps1
```