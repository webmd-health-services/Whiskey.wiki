# Overview

The `Exec` task runs an executable command. Pass the command to run to the `Command` property. The task parses the value of the `Command` property into the command to execute and its arguments. It uses PowerShell's `&` operator to run the executable, so that arguments will be passed as-is, with no escaping, e.g. `& $executablePath $arguments`. 

A note on quotes: YAML strings are usually single-quoted (e.g. `'Value'`) or double-quoted (e.g. `"Value"`). If you're using a single quoted string and need to insert a single quote, escape it by using two single quotes, e.g. `'escape: '''` is converted to `escape '`. If you're using a double-quoted string and need to insert a double quote, escape it with `\`, e.g. `"escape: \""` is converted to `escape: "`. YAML supports other escape sequences in double-quoted strings. The full list of escape sequences is in the [YAML specification](http://yaml.org/spec/current.html).

If you're having problems with the `Command` property executing and passing arguments correctly, use the `Path` and `Argument` properties to explicitly define the executable to run and the arguments. The `Path` can be the name of an executable that can be found in the `PATH` environment variable, a path relative to your `whiskey.yml` file's directory, or an absolute path.

The task will fail if the executable returns a non-zero exit code. Use the `SuccessExitCode` property to configure the task to interpret other exit codes as success.

The `Exec` task runs in all modes: during initialization, build, and clean modes. If you want executable to only run in one mode, use the `OnlyDuring` property to specify the only mode you want it to run in or the `ExceptDuring` property to specify the run mode you don't want it to run in.

The `Exec` task is Whiskey's default task. If it parses a task and can't find a matching task with that name, it assumes the task is actually a command to execute.

# Properties

* `Command` (*default*; *mandatory* unless `Path` is used): the executable command and arguments to run.
* `Path` (*mandatory* unless `Command` is used): the path to the executable to run. This can be the name of an executable if it is in your PATH environment variable, a path relative to the `whiskey.yml` file, or an absolute path.
* `Argument`: a list of arguments to pass to the executable. Read the documentation above for notes on how to properly escape arguments. Ignored if `Command` is used. Only used if `Path` is given.
* `SuccessExitCode`: a list of exit codes that the `Exec` task should interpret to mean the executable's process exited successfully. The list can include individual exit codes and certain range operators (ie. '>=1', '<=2', '>3', '<4', '5..10' ). An exit code only needs to match a single code or range to be evaluated as successful. The default is `0`.

# Examples

## Example 1

```yaml
Build:
- cmd /C dir C:\
```

Demonstrates that the `Exec` task is the default task and any item in a build pipeline that doesn't match a known task name is treated as a command to execute.

## Example 2
```yaml

Build:
- Exec:
    Command: cmd /C dir C:\
    WorkingDirectory: dir
```

Demonstrates how to call `Exec` using global task properties.

## Example 3

```yaml
Build:
- Exec:
    Path: robocopy.exe
    Argument:
    - C:\Source
    - C:\Destination
    - /MIR
    SuccessExitCode:
    - 10
    - 12
    - <8
    - >=28
```

This example demonstrates how to use the `Path` and `Argument` properties to avoid any problems with parsing commands and arguments with the `Command` property.

## Example 4

```yaml
Build:
- Exec: robocopy.exe "C:\Source Folder" C:\Destination Folder '/MIR'
  SuccessExitCode: [ '<8', 10, 12, '>=28' ]
```

This example demonstrates the `Exec` task's simplified syntax and is the shorter, terser version of example 3.

Note that when you use this task style syntax, you the task name ***must*** be the first item in the YAML task map.

## Example 5

```yaml
Build:
- Exec: cmd.exe /C init.bat
  ExceptDuring: Clean
```

Demonstrates how to run an executable except when the build is cleaning. If you have an executable you want to use to initialize your build environment, it should run during the build and initialize modes. Set the `ExceptDuring` property to `Clean` to make that happen.

Note that when you use this task style syntax, you the task name ***must*** be the first item in the YAML task map.

## Example 5

```yaml
Build:
- Exec: cmd.exe /C clean.bat
  OnlyDuring: Clean
```

Demonstrates how to run an executable in a specific mode. In this example, the cmd.exe executable will only run the clean.bat script when the build is cleaning.

Note that when you use this task style syntax, you the task name ***must*** be the first item in the YAML task map.