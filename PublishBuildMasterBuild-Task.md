
# Overview

The `PublishBuildMasterBuild` task creates a build in BuildMaster. By default, it also starts a deployment of the build to the first stage of the build's deployment pipeline. It uses the `New-BMBuild` function from the `BuildMasterAutomation` module to create the build. It uses the `Publish-BMReleaseBuild` to start the deployment.

Set the `ApplicationName` property to the name of the application in BuildMaster where the build should be published. Set the `ReleaseName` property to the name of the release in BuildMaster where the package should be published *or*, if not using releases, set the `PipelineName` property to the name of the pipeline the build should use. Set the `Url` property to the base URL to BuildMaster. Set the `ApiKeyID` property to the ID of the API key to use when publishing the build to BuildMaster. Use the `Add-WhiskeyApiKey` to add your API key.

Set the `DeployTo` property to map an SCM branch to its corresponding BuildMaster release where packages should be created and deployed. `BranchName` and `ReleaseName` are required. The task will fail if the current branch is not mapped to an existing release. `StartAtStage` and `SkipDeploy` are optional. By default, a deployment will start at the first stage of a release pipeline and will not be skipped.

This task downloads and uses the [BuildMasterAutomation PowerShell module](https://www.powershellgallery.com/packages/BuildMasterAutomation).


# Properties

* `ApplicationName` (*mandatory*): the name of the application in BuildMaster where the build should be published.
* `ReleaseName` or `PipelineName` (*mandatory*):
  * `ReleaseName`: the name of the release in BuildMaster where the build should be published.
  * `PipelineName`: the name of the pipeline in BuildMaster that should be used to deploy the build.
* `Url` (*mandatory*): the BuildMaster URI where the build should be published.
* `ApiKeyID` (*mandatory*): the ID of the API key to use when publishing the build to BuildMaster. Use the `Add-WhiskeyApiKey` to add your API key.
* `Variable`: the variables to configure in BuildMaster unique to this build . By default, the build will not have any build-level variables.
* `BuildNumber`: the name of the build that will be created in BuildMaster. By default, the build will be named "MajorVersion.MinorVersion.PatchVersion"
* `StartAtStage`: the stage of the release pipeline where the build should start its deployment. By default, the build will be released to the first stage of the pipeline.
* `SkipDeploy`: the release build should be created, but not automatically deployed. By default, the build deployment will be started.
* `BuildMasterAutomationVersion`: the version of the BuildMasterAutomation PowerShell module to use. The default is the latest 0.5.* version. Be careful about changing the version. The task may not support newer/olders versions.


# Examples

## Example 1

```yaml
Publish:
- PublishBuildMasterBuild:
    ApplicationName: TestApplication
    ReleaseName: ProdRelease
    Url: https://buildmaster.example.com
    ApiKeyID: buildmaster.example.com
```
    
Demonstrates the minimal configuration needed to create and deploy a build. In this case, a build will be created on the `ProdRelease` release of the `TestApplication` application at `https://buildmaster.example.com` using the API key with the `buildmaster.example.com` ID. The build will be deployed to the first stage of the release's pipeline.

## Example 2

```yaml
Publish:
- PublishBuildMasterBuild:
    ApplicationName: TestApplication
    ReleaseName: ProdRelease
    Url: https://buildmaster.example.com
    ApiKeyID: buildmaster.example.com
    BuildNumber: TestPackage
    StartAtStage: TestStaging
```
In this case, the build will be named `TestPackage` instead of the default "MajorVersion.MinorVersion.PatchVersion". The build will be deployed to `TestStaging` stage of the `ProdRelease` release's pipeline.

## Example 3

```yaml
Publish:
- PublishBuildMasterBuild:
    ApplicationName: TestApplication
    ReleaseName: ProdRelease
    Url: https://buildmaster.example.com
    ApiKeyID: buildmaster.example.com
    SkipDeploy: true
```

In this case, a build will be created on the `ProdRelease` release of the `TestApplication` application. The build will not be deployed because the `SkipDeploy` property is defined.

## Example 4

```yaml
Publish:
- PublishBuildMasterBuild:
    ApplicationName: TestApplication
    PipelineName: ProdPipeline
    Url: https://buildmaster.example.com
    ApiKeyID: buildmaster.example.com
```

Demonstrates how to publish a build for a release-less application.