Please see the [readme](https://github.com/ctaggart/SourceLink) first.

SourceLink version 2 is much different than version 1, but with the same goal. Please update to version 2. It is cross platform and much smaller thanks to the [Portable PDB](https://github.com/dotnet/core/blob/master/Documentation/diagnostics/portable_pdb.md) format.

Here is the [General, Debugging, Options Dialog Box](https://docs.microsoft.com/en-us/visualstudio/debugger/general-debugging-options-dialog-box) from Visual Studio 2017:
![image](https://cloud.githubusercontent.com/assets/80104/23337630/001cedb6-fbba-11e6-9c44-68f4c826470c.png)

### Enable source server support
[SourceLink v1](https://github.com/ctaggart/SourceLink/wiki/SourceLink-v1) automates [source indexing](http://msdn.microsoft.com/en-us/library/windows/hardware/ff556898.aspx) of Windows PDB files. It enables the source code repostiory to be the [source server](http://msdn.microsoft.com/en-us/library/windows/desktop/ms680641.aspx) by updating the Windows PDB files with a source index of https links. Source indexing is done by modifying the Windows PDB file after a compile.

### Enable source link support
SourceLink v2 helps enable source link support using the [Portable PDB](https://github.com/dotnet/core/blob/master/Documentation/diagnostics/portable_pdb.md) format. They are cross platform and several times smaller than Windows PDB files. The implementation and specification are open source. Source link support [has documentation](https://github.com/dotnet/core/blob/master/Documentation/diagnostics/source_link.md) and is [in the Portable PDB spec](https://github.com/dotnet/corefx/blob/master/src/System.Reflection.Metadata/specs/PortablePdb-Metadata.md#SourceLink). The source link JSON file is built before the compile and the .NET compilers embeds it in the Portable PDB file. The compilers shipped with Visual Studio 2017 and with the DotNet SDKs support the `/sourcelink` option. Here is the relevant help from the C# compiler:
```
. "C:\Program Files\dotnet\sdk\1.0.0\Roslyn\RunCsc.cmd" /?

 /debug:{full|pdbonly|portable|embedded}
                               Specify debugging type ('full' is default,
                               'portable' is a cross-platform format,
                               'embedded' is a cross-platform format embedded into
                               the target .dll or .exe)
                               
 /embed                        Embed all source files in the PDB.
 
 /embed:<file list>            Embed specific files in the PDB
 
 /sourcelink:<file>            Source link info to embed into Portable PDB.
```

## Documentation
* Version 1 is documented on the [SourceLink v1](https://github.com/ctaggart/SourceLink/wiki/SourceLink-v1) page.
  * The covers `SourceLink.Fake` that has been downloaded over 140,000 times as of 2017-02.
  * It also covers `SourceLink.exe`, the other way that v1 was distributed via Chocolatey.
* The [Visual Studio](https://github.com/ctaggart/SourceLink/wiki/Visual-Studio) page covers source linking support in Visual Studio.
* For the history of SourceLink, take a look at [Release Notes](https://github.com/ctaggart/SourceLink/wiki/Release-Notes) and [Blog Posts](https://github.com/ctaggart/SourceLink/wiki/Blog-Posts).
* [Contributing](https://github.com/ctaggart/SourceLink/wiki/Contributing) covers how you can help.

## SourceLink.Create.CommandLine

By default `SourceLink.Create.CommandLine` will try to process GitHub and BitBucket cloned repositories. You can specify a specific server type by setting the `SourceLinkServerType` MSBuild property like `/p:SourceLinkServerType=GitHub`, `/p:SourceLinkServerType=BitBucket`, `/p:SourceLinkServerType=BitBucketServer` or `/p:SourceLinkServerType=GitLab`.

## SourceLinkCreate MSBuild property

You can control when it runs by setting the MSBuild property `/p:SourceLinkCreate=true`. That property is set to `true` by default on build servers that set `CI` or `BUILD_NUMBER` environment variables. In general these tools are meant to be run only on build servers.

# dotnet sourcelink-git

Please follow the quick start if you are just getting started. `SourceLink.Create.CommandLine` uses the `git` commandline by default, does not use `dotnet`, and has been easier for new users to understand.

`SourceLink.Create.GitHub`, `SourceLink.Create.BitBucket` and `SourceLink.Create.BitBucketServer` use `dotnet sourcelink-git`, which accesses the git information using [libgit2sharp](https://github.com/libgit2/libgit2sharp). This allows some additional features. It verifies that all of the source files are in the git repository and that their checksums match. If checksums do not match due to line endings, it will automatically fix them to match the git repository like endings of `lf`. If a source file's checksum still does not match, it will be embedded. If the source file is not in the git repository, it will be embedded. All of these settings are configurable.

``` xml
<PackageReference Include="SourceLink.Create.GitHub" Version="2.7.4" PrivateAssets="all" />
<DotNetCliToolReference Include="dotnet-sourcelink-git" Version="2.7.4" />
```

## Test
`dotnet sourcelink test` may also be run by using the `SourceLink.Test` MSBuild targets.
``` xml
<PackageReference Include="SourceLink.Test" Version="2.7.4" PrivateAssets="all" />
```
Just like the `SourceLinkCreate` property, you can control when it is enabled by setting the `SourceLinkTest` property.

There are example of how to test from FAKE and Cake too.

## Examples
- [Rx.NET](https://github.com/ctaggart/SourceLink/issues/167#issuecomment-297423617)
- [ASP.NET MVC](https://github.com/ctaggart/SourceLink/issues/173)

## Support
For support, please add an issue on GitHub or with the [sourcelink tag](http://stackoverflow.com/tags/sourcelink) on StackOverflow. If you want to tweet how much you love this project, please do mention [@cmr0n](https://twitter.com/cmr0n).