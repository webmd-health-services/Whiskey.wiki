# Overview

You can define and use variables in your whiskey.yml file. Use variables with this syntax: `$(VARIABLE_NAME)`. The variable name must be enclosed in `$()`. If you want to include a literal `$(` in your whiskey.yml file, escape the dollar-sign by adding using two dollar signs, e.g. `$$(`.

You can add string variables to your build using Whiskey's `Variable` task. You can also add variables in your build script using the `Add-WhiskeyVariable` function. The value retains its type until the task that uses the variable begins, at which point it is converted to a string.

**All static properties on .NET's [Environment](https://docs.microsoft.com/en-us/dotnet/api/system.environment#properties) class** are available as variables, using the property's name. They retain their underlying type, so you can call their methods/properties (see below). 

**All environment variables may be used as variables** by using their name. For example. `$(PATH)` would resolve to the current user's `PATH` environment variable. All environment variable's are [Strings](https://docs.microsoft.com/en-us/dotnet/api/system.string). Since environment variable vary between operating systems, we recommend you use one of the static properties on .NET's [Environment](https://docs.microsoft.com/en-us/dotnet/api/system.environment#properties) to get system information.


# Invoking Variable Members

You are allowed to call object members on variables. Use the dot syntax, e.g. `$(WHISKEY_SCM_URI.Host)`, `$(WHISKEY_SCM_COMMIT_ID.Substring(0,7))`. When calling methods, separate parameters with commas. If you want to use a comma as or in the value of a parameter, quote it with double or single quotes. Whitespace is ignored unless it is quoted by either single or double quotes, e.g.

```yaml
$(Variable.Replace(  " some string ",    " another string "  ))
```

To use a double or single quote inside a double or single quoted string, double the quote character, e.g.

```yaml
$(Variable.Replace(" ""quote"" ", " ""another quote"" "))
```

# Built-in Variables

Whiskey has the following built-in variables.

| Name               | Type          | Description |
|--------------------|---------------|-------------|
| `WHISKEY_BUILD_ID`                  | [String](https://docs.microsoft.com/en-us/dotnet/api/system.string) | The unique ID for the current build across all builds. |
| `WHISKEY_BUILD_NUMBER`               | [Int32](https://docs.micrososft.com/en-us/dotnet/api/system.int32) | The unique number/ID for the current build. Unique to the current build only. Build servers usually increment this number every time a new build runs. |
| `WHISKEY_BUILD_ROOT`                | [DirectoryInfo](https://docs.microsoft.com/en-us/dotnet/api/system.io.directoryinfo) | The directory where your whiskey.yml file is. |
| `WHISKEY_BUILD_SERVER_NAME`         | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The computer name of the current build server. |
| `WHISKEY_BUILD_STARTED_AT`          | [DateTime](https://docs.micrososft.com/en-us/dotnet/api/system.datetime) | The date/time the build started. |
| `WHISKEY_BUILD_URI`                 | [Uri](https://docs.micrososft.com/en-us/dotnet/api/system.uri) | The URI to the current build. This is where you can find build results. |
| `WHISKEY_ENVIRONMENT`               | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The environment of the current build. This is the same environment passed to Whiskey's `New-WhiskeyContext`. |
| `WHISKEY_JOB_URI`                   | [Uri](https://docs.micrososft.com/en-us/dotnet/api/system.uri) | The URI to the project/job. This is the URI where you can see all the builds for a given project/job. |
| `WHISKEY_MSBUILD_CONFIGURATION`     | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The configuration used when running any MSBuild task. This is always `Debug` when run by developers and `Release` otherwise. |
| `WHISKEY_OUTPUT_DIRECTORY`          | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The path to the directory where build results, packages, and other output is put. Usually it is in a `.output` directory in the build root.  |
| `WHISKEY_PIPELINE_NAME`             | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The name of the Whiskey pipeline that is currently running. |
| `WHISKEY_SCM_BRANCH`                | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The branch on which the current build is running. |
| `WHISKEY_SCM_COMMIT_ID`             | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The commit ID/hash that is currently building. |
| `WHISKEY_SCM_URI`                   | [Uri](https://docs.micrososft.com/en-us/dotnet/api/system.uri) | The URI to the source control management repository where the source code for the current build came from. |
| `WHISKEY_SEMVER1`                   | [SemanticVersion](#semanticversion) | The [semver version 1](https://semver.org/spec/v1.0.0.html) version for the current build. |
| `WHISKEY_SEMVER1_VERSION`           | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The MAJOR.MINOR.PATCH portion of the [semver version 1](https://semver.org/spec/v1.0.0.html) version for the current build. |
| `WHISKEY_SEMVER2`                   | [SemanticVersion](#semanticversion) | The [semver version 2](https://semver.org/spec/v2.0.0.html) version for the current build. |
| `WHISKEY_SEMVER2_NO_BUILD_METADATA` | [SemanticVersion](#semanticversion) | The [semver version 2](https://semver.org/spec/v2.0.0.html) version for the current build, without any build metadata. |
| `WHISKEY_SEMVER2_PRERELEASE_ID`     | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The prerelease identifier from the prerelease label on a [semver version 2](https://semver.org/spec/v2.0.0.html) version for the current build. |
| `WHISKEY_SEMVER2_VERSION`           | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The `MAJOR.MINOR.PATCH` portion of the [semver version 2](https://semver.org/spec/v2.0.0.html)version for the current build. |
| `WHISKEY_TASK_NAME`                 | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | The name of the currently executing task. |
| `WHISKEY_TASK_TEMP_DIRECTORY`       | [DirectoryInfo](https://docs.microsoft.com/en-us/dotnet/api/system.io.directoryinfo) | The path to the temporary directory created for the currently executing task. A task's temporary directory is deleted after the task runs. |
| `WHISKEY_TEMP_DIRECTORY`            | [DirectoryInfo](https://docs.microsoft.com/en-us/dotnet/api/system.io.directoryinfo) | The path to the global/system temporary directory. Uses `System.IO.Path.GetTempPath()` to get the temporary directory path. |
| `WHISKEY_VERSION`                   | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | A `System.Version` compatible version for the current build (i.e. a semantic version without any prerelease or build metadata). |

# `SemanticVersion`

Here are the properties available on Whiskey's `SemanticVersion` type.

| Property | Type | Description |
|----------|------|-------------|
| Major    | [Int32](https://docs.micrososft.com/en-us/dotnet/api/system.int32) | The major portion (i.e. first number) of the version number. |
| Minor    | [Int32](https://docs.micrososft.com/en-us/dotnet/api/system.int32) | The minor portion (i.e. second number) of the version number. |
| Patch    | [Int32](https://docs.micrososft.com/en-us/dotnet/api/system.int32) | The patch portion (i.e. third numbrer) of the version number. |
| Prerelease | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | Prerelease metadata, if any. |
| Build | [String](https://docs.micrososft.com/en-us/dotnet/api/system.string) | Build metadata, if any. |