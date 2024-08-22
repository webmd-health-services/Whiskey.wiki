
# Overview

The `Version` task sets the version for the current build. Whiskey only supports [semantic versions](http://semver.org).

You can set the version explicitly with the `Version` property. Whiskey can read the version from:

* a .NET Core .csproj file
* a PowerShell module manifest
* a Node package.json file
* a Chef cookbook's metadata.rb file

Set the `Path` property to the path to the file to read from. If it is unsupported or doesn't contain a version, the build will fail.

You can set custom prerelease metadata with the `Prerelease` property and custom build metadata with the `Build` property. These properties overwrite any existing prerelease version of build metadata from the `Version` property or the version read from a file. Prerelease metadata must only consist of letters, numbers, periods, or hyphens. Build metadata has the same restriction, but Whiskey replaces all non letters, numbers, and periods with hyphens (since build metadata typically comes from systems that don't have these restrictions).

When run by a developer, the version will never have any build metadata (i.e. build metadata is only available when running under/by a build server).

## Per-Branch Prerelease Metadata

The `Prerelease` property also allows you to have different prerelease metadata on different branches. Set the `Prerelease` property to a list of key/value pairs. The key should be a wildcard pattern that matches branch names. The value should be the prerelease metadata to use on any branch that matches that wildcard. The `Version` task uses the first item that matches the current branch.

So, if you wanted to publish alpha versions in branches that begin with "feature/" and beta versions on a branch named "develop", your "Prerelease" property would look like this:

```yaml
Build:
- Version:
    Version: 5.6.3
    Prerelease:
    - feature/*: alpha.$(WHISKEY_BUILD_NUMBER)
    - develop: beta.$(WHISKEY_BUILD_NUMBER)
```



## Reading Versions from Files

Some frameworks and platforms already have well-known locations they expect you to put your version number. Whiskey can read your version from some of these files.

### PowerShell Module Manifest

Your module manifest must be formatted correctly and contain the `ModuleVersion` property, e.g.

```powershell
@{
    # ...snip...
    ModuleVersion = '0.31.0'
    # ...snip...
}
```

### Node package.json

Whiskey looks for a "version" property on the root object, e.g.

```json
{
    "name": "some node module name",
    "version": "0.31.0",
    "description": "some description",
    "// ...snip..."
}
```

### .NET Core .csproj

Whiskey looks for a "Version" element under a "PropertyGroup" element under the project's root "Project" element, e.g.

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <!-- ...snip... -->
        <Version>0.31.0</Version>
        <!-- ...snip... -->
    </PropertyGroup>
    <!-- ...snip... -->
</Project>
```

### Chef Cookbook metadata.rb

Whiskey looks for a "version '0.0.0'" at the beginning of a line in the metadata.rb file, e.g.

```ruby
name 'cookbook_name'
description 'Installs/Configures cookbook_name'
version '0.1.0'
chef_version '>= 12.14' if respond_to?(:chef_version)
```

## Automatic Patch and Prerelease Version Numbers

The `Version` task also automatically sets the patch and prerelease version numbers for Node.js modules, PowerShell modules, .NET libraries, and ProGet universal packages. The task looks up the latest version of the package and uses that to set the next patch and/or prerelease version number. To disable this feature, set the `SkipPackageLookup` task property to `true`.

If `Path` is a PowerShell module manifest file, the task uses `Find-Module` to get the list of published versions.

If `Path` is a Node.js package.json file, the task runs `npm show PACKAGE_NAME versions --json` to get the list of published versions. PACKAGE_NAME is read from the package.json's `name` property.

If `Path` is a .csproj file, the task uses `Find-Package -ProviderName 'NuGet'` from the PackageManagement PowerShell module and the package ID from the .csproj file's `PackageId` property to get the list of published versions. Set a custom package ID with the `NuGetPackageId` property.

For universal packages, you must set the `ProGetUrl`, `UPackFeedName`, and `UPackName` to the ProGet server URL, name of the universal package feed, and package name (including any group name), respectively. The task uses the ProGet API to get the list of published versions.

### Prerelease Version Number

To determine the prerelease version number for the current build, the task finds the most recent version published that matches the `MAJOR.MINOR.PATCH-LABEL.` of the current build, finds the prerelease number, and increments it by one. The current/default prerelease version number must have a number in it. That number is replaced with what the task determines is the next number.

### Patch Number

By default, the `Version` task does *not* set the patch number. Set the task's `IncrementPatchVersion` property to `true` to enable this feature.

To determine the patch number for the current build, the task finds the most recent version published that matches the `MAJOR.MINOR` of the current build, finds the highest patch number, and increments that patch number by one.

# Properties

## Common

* `Version` (*default*): The version for the current build.
* `Path`: The path to a file from which Whiskey will read the current version. Whiskey supports .NET Core .csproj files, PowerShell module manifests, or Node package.json files.
* `Prerelease`: Any custom prerelease metadata to add to the version. This will overwrite any existing prerelease metadata. You usually only use this property when reading a version from a file with the `Path` property since some platforms don't support prerelease metadata. Must contain a number for the task to determine and set the prerelease version number from published package versions.
* `Build`: Any custom build metadata to add to the version. This will overwrite any existing build metadata. You usually only use this property when reading a version from a file with the `Path` property since some platforms don't natively support prerelease metadata.
* `SkipPackageLookup`: if set the `true`, the task won't determine the next prerelease and/or patch number based on published package versions. The default is `false`.
* `IncrementPatchVersion`: base the patch number on published packages. Gets the patch version number from latest package that matches the `MAJOR.MINOR` version numbers and increments it by one.
* `IncrementPrereleaseVersion`: base the prelease number on published packages. Gets the prerelease version number from the latest package that matches the `MAJOR.MINOR.PATCH-PRERELEASE` of the current build and increments it by one.

## NuGet Packages

* `NuGetPackageID`: when determining the next prerelease version number, the NuGet package ID of the package to look at. If the `Path` property is a `.csproj` file, the default is the `PackageId` property from that file. If the `PackageId` property doesn't exist, no lookup is done.

## ProGet Universal Packages

* `UPackName`: the name of the ProGet universal package to use when determining the next prerelease number.
* `UPackGroupName`: the name of the universal package's group.
* `ProGetUrl`: the URL to the ProGet server where the `UPackFeedName` universal package feed is located to determine the package's next prerelease number.
* `UPackFeedName`: the name of the ProGet universal package feed containing the `UPackName` package to use to determine the next prerelease number.
* `UPackFeedCredentialID`: the credential ID of the credential to use when making API calls to ProGet.
* `UPackFeedApiKeyID`: the API key ID of the API key to use when making API calls to ProGet.


# Examples

## Example 1

```yaml
Build:
- Version: 5.6.3
```

Demonstrates the simplest syntax to set the version for the current build. Do this if you want to completely control the version for every build.


## Example 1

```yaml
Build:
- Version: 5.6.3
  OnlyBy: BuildServer
```

Demonstrates that when using the simple syntax for setting the version for the current build and using other properties, the task name ***must*** be the first item in the YAML task map.


## Example 2

```yaml
Build:
- Version:
    Version: 5.6.3
    OnlyBy: BuildServer
```

Demonstrates the standard syntax to set the version for the current build. Do this if you want to use other properties.


## Example 3

```yaml
Build:
- Version: $(WHISKEY_BUILD_STARTED_AT.ToString('yyyy.M.d'))+$(WHISKEY_BUILD_NUMBER).$(WHISKEY_SCM_BRANCH).$(WHISKEY_SCM_COMMIT_ID.Substring(0,7))
```

Demonstrates how to use a dynamic, date-based version number. In this example, if the current date is 6 Feb. 2018, the current build number is `43`, your current branch is `develop`, and your current commit ID is `c7d950be9982156d5d9aaa1a6c23594eaaba9b27`, your version number would be '2018.2.16+43.develop.c7d950b'.

This is a useful strategy for versioning applications that don't expose an API so don't technically need to be semantically versioned.


## Example 4

```yaml
Build:
- Version:
    Path: Whiskey\Whiskey.psd1
    Prerelease: alpha.$(WHISKEY_BUILD_NUMBER)
    Build: $(WHISKEY_SCM_BRANCH).$(WHISKEY_SCM_COMMIT_ID.Substring(0,7))
```

Demonstrates how to read the version from a file, in this case a PowerShell module manifest. Since PowerShell doesn't support semantic versions, it uses the `Prerelease` and `Build` properties to add that metadata to the version. This metadata may or may not be used by other tasks in your build.


## Example 5

```yaml
Build:
- Version:
    Path: Assembly\Whiskey.csproj
    Prerelease:
    - feature/*: alpha.$(WHISKEY_BUILD_NUMBER)
    - bugfix/*: beta.$(WHISKEY_BUILD_NUMBER)
    - develop: beta.$(WHISKEY_BUILD_NUMBER)
    - release: rc.$(WHISKEY_BUILD_NUMBER)
    - hotfix/*: rc.$(WHISKEY_BUILD_NUMBER)
```

Demonstrates how to have custom prerelease metadata on different branches. Set the "Prerelease" element to a list of key/value pairs. The keys are wildcard patterns that match branch names in your source code repository. The value is the prerelease metadata to use.

In this example, if the current build number is 43, all builds on branches that match the wildcard pattern "feature/*" would have prerelease be "alpha.43", branches that matched pattern "bugfix/*" would have prerelease "beta.43", etc.


## Example 6

```yaml
Build:
- Version:
    Version: 4.5.6
- Version:
    OnlyBy: BuildServer
    Prerelease: alpha.$(WHISKEY_BUILD_NUMBER)
    Build: $(WHISKEY_SCM_BRANCH).$(WHISKEY_SCM_COMMIT_ID.Substring(0,7))
```

Demonstrates that you can use the Version task to set just the Prerelease version and the Build metadata without affecting the version number. In this example, when being bun by a developer, the version number will be 4.5.6; when being run by the build server, the version number will be "4.5.6-alpha.6+develop.775e171" (assuming the current branch is "develop" and the current commit is "775e1711a1fe190f59f4c46ae3063f12e0040e58").
