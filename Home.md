## Uploading the NuGet Package
**Microsoft Visual Studio Instructions**

1) Right-click `References` and `Manage NuGet Packages...`. Install `CreateNewNuGetPackageFromProjectAfterEachBuild` if it isn't already installed. 

2) Change version number in Config.ps1 file to new version number.(This file is present in _CreateNewNuGetPackage folder)

3) Building a Microsoft Visual Studio project will produce a `.nupkg` file in the project's `\bin\release` folder.

You can visit nuget.org to upload the `.nupkg` file. Login with our azuredev@redshepherd.com Microsoft Account.