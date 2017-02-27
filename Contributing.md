SourceLink v2 has been designed in a modular way, so that hopefully it is easy to extend and contribute to. It is a set of [DotNet command-line interface extensions](https://docs.microsoft.com/en-us/dotnet/articles/core/tools/extensibility#per-project-based-extensibility) that are wrapped by a set of [MSBuild packages](https://docs.microsoft.com/en-us/nuget/create-packages/creating-a-package#including-msbuild-props-and-targets-in-a-package). It will be submitted to [join the .NET Foundation](https://github.com/ctaggart/SourceLink/issues/138) in hopes of becoming more widely adopted and contributed to.

SourceLink v1 source indexing code was ported to C# for [GitLink](https://github.com/GitTools/GitLink) and then it was forked to be [PdbGit](https://github.com/AArnott/PdbGit). Those two are merging back. For source linking, all of that critical functionality has been baked into the C#/VB/F# compilers and System.Reflection.Metadata. Things have changed significantly and I'm hoping this time, we can work together more. There has already been some good collaboration. [LibGit2Sharp.Portable](https://www.nuget.org/packages/LibGit2Sharp.Portable/) was published by the PdbGit author so that [dotnet-sourelink-git](https://www.nuget.org/packages/dotnet-sourcelink-git) would work.

I'm hoping additional tools and providers can be created following the same rough pattern. Ideas:
* SourceLink.Create.Bitbucket
* SourceLink.Create.VisualStudioTeamServices
* dotnet-sourcelink-svn
* dotnet-sourcelink-tfvc

### TFS
It would be great to see TFS and Visual Studio Online support. Back when I was working with TFS 2013, the compatible URL was:
```
"$tfs/_api/_versioncontrol/itemContent?repositoryId=$repo&path=%var2&version=GC{0}&contentOnly=false&__v=5"
```