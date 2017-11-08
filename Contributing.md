I would like to see this more of a community effort. I would like to [make this project a .NET Foundation project](https://github.com/ctaggart/SourceLink/issues/138). If you can help make that happen, please let me know. I welcome new contributors.

## Issues
Here are some related issues that could use assistance.
* ~~[roslyn #12759](https://github.com/dotnet/roslyn/issues/12759) (Portable) Source Link~~
* ~~[nuget #1696](https://github.com/NuGet/Home/issues/1696) Proposal for better symbol handling~~
* ~~[nuget #4142](https://github.com/NuGet/Home/issues/4142) msbuild /t:Pack always creates seperate symbols package~~
* [roslyn #15206](https://github.com/dotnet/roslyn/pull/15206) include portable pdb in nupkg
* [roslyn #3](https://github.com/dotnet/roslyn/issues/3) Add symbol files(.pdb/source) to NuGet packages
* [aspnet/universe #131](https://github.com/aspnet/Universe/issues/131) Source Index and pack .pdb files into regular .nupkg

## Design
SourceLink v2 has been designed in a modular way, so that hopefully it is easy to extend and contribute to. It is a set of [DotNet command-line interface extensions](https://docs.microsoft.com/en-us/dotnet/articles/core/tools/extensibility#per-project-based-extensibility) that are wrapped by a set of [MSBuild packages](https://docs.microsoft.com/en-us/nuget/create-packages/creating-a-package#including-msbuild-props-and-targets-in-a-package). It will be submitted to [join the .NET Foundation](https://github.com/ctaggart/SourceLink/issues/138) in hopes of becoming more widely adopted and contributed to.

## Forks
SourceLink v1 source indexing code was ported to C# for [GitLink](https://github.com/GitTools/GitLink) and then it was forked to be [PdbGit](https://github.com/AArnott/PdbGit). Those two are merging back. For source linking, all of that critical functionality has been baked into the C#/VB/F# compilers and System.Reflection.Metadata. Things have changed significantly and I'm hoping this time, we can work together more. There has already been some good collaboration. [LibGit2Sharp.Portable](https://www.nuget.org/packages/LibGit2Sharp.Portable/) was published by the PdbGit author so that [dotnet-sourelink-git](https://www.nuget.org/packages/dotnet-sourcelink-git) would work.

## Ideas
I'm hoping additional tools and providers can be created following the same rough pattern. Ideas:
* SourceLink.Create.Bitbucket
* SourceLink.Create.VisualStudioTeamServices
* dotnet-sourcelink-svn
* dotnet-sourcelink-tfvc

#### TFS
It would be great to see TFS and Visual Studio Online support.

TFS 2013 example:
```
"$tfs/_api/_versioncontrol/itemContent?repositoryId=$repo&path=%var2&version=GC{0}&contentOnly=false&__v=5"
```
VSTS example with predefined VSTS variables:
```
$(System.TeamFoundationCollectionUri)/$(System.TeamProjectId)/_api/_versioncontrol/itemContent?repositoryId=$(Build.Repository.Id)&path={{URL_ENCODED_FILE_PATH}}&version=GC$(Build.SourceVersion)&contentOnly=true&__v=5
```

Note that the `contentOnly` query parameter decides whether to just view the raw file or trigger a download.
```
contentOnly=true -> raw file view
contentOnly=false -> trigger browser download prompt
```