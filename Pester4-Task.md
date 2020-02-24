
# Overview

The `Pester4` task runs tests using Pester 4. You pass the path(s) to test to the `Path` property. If any test fails, the build will fail.

Wildcard patterns are allowed in the `Path` property and are resolved before being passed to Pester. You can filter out items from this list with the `Exclude` property, which is a list of wildcard patterns. Any path whose full path matches any filter in the exclude list is not run. (In Whiskey 0.44.0 and later, you can use any directory separator for items in the exclude list. In earlier versions, you must use separators that match the build's platform.)

Pester is installed using the PowerShellGet module's `Save-Module` function. The module is installed to the `PSModules` directory into the current working directory.

Test reports are saved to the output directory in NUnit XML format. The report files are named `pester+RANDOM_STRING.xml`, where `RANDOM_STRING` is a random strings of characters.

When running under AppVeyor, test results are also automatically posted to your build's test results.

It is hard, in some build tools, to track down your longest running tests and Describe blocks. The `Pester4` task can output two reports that will show you the longest running It and Describe blocks. The `DescribeDurationReportCount` property controls how many rows to show in the Describe Duration Report, which shows the duration of every Describe block that was run, from longest to shortest duration. The `ItDurationReportCount` property controls how many rows to show in the It Duration Report, which shows the duration of all It blocks that were run, from longest to shortest durations.

# Properties

* `Script` (*mandatory*): the items to pass to the [`Invoke-Pester` function's `Script` parameter](https://pester.dev/docs/commands/Invoke-Pester#-script). This is usually a list of paths or a list of objects with a `Path` property. All [[paths]] are resolved relative to the current working directory.
* `Exclude`: wildcard patterns to exclude paths matched by wildcard patterns in the `Path` property. Patterns are matched against the full path of items in the `Path` property. Verbose output will show 
* `Version`: the version of Pester 4 to use. Defaults to the latest version of Pester 4. Wildcards are supported if you want to pin to a specific minor version, e.g. `4.0.*` will use the latest `4.0` version, but never `4.1` or later.
* `Argument`: a list of additional parameters to pass to the `Invoke-Pester` function.
* `NoJob`: by default, the task runs Pester in a background job/process. Otherwise, tests run in Whiskey's private scope. If you don't want to run in a background job, set this to `true`.
* `DescribeDurationReportCount`: the number of rows to show in the Describe Duration Report. The default is `0`. The Describe Duration Report shows Describe block execution durations in your build output, sorted by longest running to shortest running. This property controls how many rows to show in the report.
* `ItDurationReportCount`: the number of rows to show in the It Duration Report. The default is `0`. The It Duration Report shows It block execution durations in your build output, sorted by longest running to shortest running. This property controls how many rows to show in the report.


# Examples

## Example 1

```yaml
Build:
- Pester4:
    Script: Test\*.ps1
```

Demonstrates how to run Pester tests using Pester 4. In this case, all the tests in files that match the wildcard `Test\*.ps1` are run.

## Example 2

```yaml
Build:
- Pester4:
    Script: Test\*.ps1
    Version: 4.0.6
```

Demonstrates how to pin to a specific version of Pester 4. In this case, Pester 4.0.6 will always be used.

## Example 3

```yaml
Build:
- Pester4:
    Script: Test\*.ps1
    DescribeDurationReportCount: 20
    ItDurationReportCount: 20
```

Demonstrates how to show the Describe Duration Report and It Duration Report after the task finishes. These reports show the duration of all Describe and It blocks that were run. In this example, the top 20 longest Describe and It blocks will be sho

## Example 3

```yaml
Build:
- Pester4:
    Script: Tests\*.Tests.ps1
    Exclude:
    - "*\\*Pester*.ps1"
    - "*\\*NUnit*.ps1"
    - "*\\*Node*.ps1"
```

Demonstrates how to use the Pester task's "Exclude" property to exclude tests from running. In this example, all tests in the Tests directory that end in ".Tests.ps1" except files whose base names contain "Pester", "NUnit", or "Node" will be run.

Each exclusion pattern that begins with an asterisk must be quoted. All backslashes in paths must be escaped.

## Example 4
```yaml
Build:
- Pester4:
    Script: 
    - Tests\One.Tests.ps1
    - Path: Tests\WithParameters.Tests.ps1
      Parameter: SomeValue
      AnotherParameter: Some Other Value
```

This example demonstrates how to use the task's `Script` property to pass parameters to Pester test scripts. Instead of passing a string, pass an object with a `Path` property. Other properties will be passed to the test script as parameter. Test script parameters are always passed as strings.

In this example, Whiskey would call Invoke-Pester like this:

```powershell
Invoke-Pester -Script '.\Tests\One.Test.ps1', @{ Path = '.\Tests\WithParameters.Tests.ps1'; Parameter = 'SomeValue'; AnotherParameter: 'Some Other Value'
```

## Example 5

```yaml
- Pester4:
    Script: Tests\SomeCommand.Tests.ps1
    TestName: OnlyRunThisTest
```

This example demonstrates how to pass additional parameters to the `Invoke-Pester` function. All parameter values are passed as strings. In this example, `Invoke-Pester` will be called like:

```powershell
Invoke-PowerShell -Script '.\Tests\SomeCommand.Tests.ps1` -TestName 'OnlyRunThisTest
```