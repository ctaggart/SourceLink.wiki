This project is now a .NET Foundation project as of 2017-11. SourceLink v2 was a very community a community effort. Version 3 is currently being designed and prototyped. This page is a placeholder for ideas on how you can contribute.

I major one is helping people upgrade from SourceLink v1 to v2.

## Forks
SourceLink v1 source indexing code was ported to C# for [GitLink](https://github.com/GitTools/GitLink) and then it was forked to be [PdbGit](https://github.com/AArnott/PdbGit). Those two are merging back. For source linking, all of that critical functionality has been baked into the C#/VB/F# compilers and System.Reflection.Metadata. Things have changed significantly and I'm hoping this time, we can work together more. There has already been some good collaboration. [LibGit2Sharp.Portable](https://www.nuget.org/packages/LibGit2Sharp.Portable/) was published by the PdbGit author so that [dotnet-sourelink-git](https://www.nuget.org/packages/dotnet-sourcelink-git) would work.