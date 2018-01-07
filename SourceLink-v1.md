Please upgrade to version 2. It is way better! Version 1 is no longer maintained or supported.


***

SourceLink version 1 is distributed a couple of ways:

[![SourceLink.Fake NuGet Status](http://img.shields.io/nuget/v/SourceLink.Fake.svg?style=flat)](https://www.nuget.org/packages/SourceLink.Fake/) [SourceLink.Fake](https://github.com/ctaggart/SourceLink/wiki/FAKE) is a component for the FAKE - F# Make

[![SourceLink.exe NuGet Status](http://img.shields.io/nuget/v/SourceLink.svg?style=flat)](https://www.nuget.org/packages/SourceLink/) [SourceLink.exe](https://github.com/ctaggart/SourceLink/wiki/SourceLink.exe) is an executable that may be installed using Chocolatey 

SourceLink v1 info can be found here:
* FAKE
* SourceLink.exe

SourceLink allows library users to download on demand the exact version of the source files that were used to build the library or application while debugging from Visual Studio or another Windows debugger. The debuggers use [srcsrv.dll](http://msdn.microsoft.com/en-us/library/windows/hardware/ff558791.aspx) to retrieve the source code. "Because the source code for a module can change between versions and over the course of years, it is important to look at the source code as it existed when the version of the module in question was built." SourceLink enables the source control management (SCM) system to be the [source server](http://msdn.microsoft.com/en-us/library/windows/desktop/ms680641.aspx) by indexing the `pdb` files with `https` links to the SCM. Access to the source code is controlled by the SCM.

## How it Works
A `dll` and `pdb` are created by a compiler. SourceLink is used to create a text file ([specification](http://msdn.microsoft.com/en-us/library/windows/desktop/ms680641.aspx)) that links source files to their raw download URLs. The [pdbstr.exe](http://msdn.microsoft.com/en-us/library/windows/hardware/ff558874.aspx) is used to save the file to a stream in the `pdb`. The NuGet package for `SourceLink.exe` includes `pdbstr.exe`. Windows debuggers use [srcsrv.dll](http://msdn.microsoft.com/en-us/library/windows/hardware/ff558791.aspx) to download the source files on demand. An `md5` checksum stored in the `pdb` by the compiler must match the `md5` checksum of the file that is downloaded. This is why [line endings](line-endings.html) are important.

## For Library Authors
Install [SourceLink.exe](https://chocolatey.org/packages/SourceLink) via chocolatey.

```
choco install SourceLink
```

If you use FAKE for .NET builds, [SourceLink.Fake](fake.html) can be used. If you use TFS, you can use SourceLink.exe or [SourceLink.Tfs](tfs.html) which allows FAKE to be used from TFS 2013 and Visual Studio Online.

![](https://cloud.githubusercontent.com/assets/80104/8490526/75457d5e-20df-11e5-90db-1e7da20e1991.png)

You can see a list of available commands simply by running `SourceLink.exe`.

![](https://cloud.githubusercontent.com/assets/80104/8490543/c9c598a0-20df-11e5-997a-bafc4dc54499.png)

The `index` command is the one that will create the index and put it in the pdb file.

![](https://cloud.githubusercontent.com/assets/80104/8490561/f873cee2-20df-11e5-95ee-b64d96418c93.png)

An example is [source indexing FSharp.Core.pdb](https://github.com/Microsoft/visualfsharp/issues/294#issuecomment-117922233):

```
SourceLink.exe index `
-pr ./src/fsharp/FSharp.Core/FSharp.Core.fsproj `
-pp Configuration Release `
-u 'https://raw.githubusercontent.com/Microsoft/visualfsharp/{0}/%var2%'
```

The pdb files can be distributed with the NuGet library, with your web app, app, or put in a symbol server. Ideally, all open source NuGet libraries in the NuGet Gallery would contain source indexed pdb files.

## For Library Users

You need to [enable source server support in Visual Studio](visualstudio.html) or other app.

### Demo: Source Code Downloads when Debugging

When the libraries are source indexed, you can step directly into the source code. It is downloaded on demand.

<iframe width="700" height="450" src="https://www.youtube.com/embed/k_jeSP_rMp8?rel=0" frameborder="0" allowfullscreen></iframe>

### Demo: Go To Source during Design Time

Visual F# Power Tools 1.8 added [Navigate to Source](http://fsprojects.github.io/VisualFSharpPowerTools/navigatetosource.html) so that you can hit F12 and view the source code during design time! It uses source indexed pdb files with [SourceLink.SymbolStore](https://www.nuget.org/packages/SourceLink.SymbolStore/).

[![](https://cloud.githubusercontent.com/assets/80104/8491836/cb10f2da-20f4-11e5-8def-b53eb5b1a3c8.png)](https://twitter.com/ploeh/status/614328824969490432)

<iframe title="YouTube video player" width="700" height="450" src="https://www.youtube.com/embed/5n3TUqMiysk?rel=0" frameborder="0" allowfullscreen></iframe>

### GitHub

SourceLink is used to source index many open source projects on GitHub. The `--url` to use when indexing should use `raw.githubusercontent.com`. It [was changed](https://developer.github.com/changes/2014-04-25-user-content-security/) from `raw.github.com` in April 2014, but the old URLs will still work with the redirects in place. Here are some example `--url` arguments:

    'https://raw.githubusercontent.com/ctaggart/SourceLink/{0}/%var2%'
    'https://raw.githubusercontent.com/octokit/octokit.net/{0}/%var2%'
    'https://raw.githubusercontent.com/Microsoft/visualfsharp/{0}/%var2%'

## Private repositories
Support for private repositories was added for SourceLink 1.0. Unfortunately, GitHub returns an HTTP 404 Not Found instead of the normal HTTP 401 Unauthorized  when authentication is required. To fix this, I created a very simple [60-line](https://github.com/ctaggart/SourceLink-Proxy/blob/master/server.ts) web service Node.js app in TypeScript. It even comes with Application Insights. It may be cloned and deployed to your server. I have an instance of it hosted on a small Azure App Service plan.

![](https://cloud.githubusercontent.com/assets/80104/8506354/a4e8fa6e-21c4-11e5-9f13-5ee8abbd9d64.png)

It is on a $56/mo plan that my Microsoft .NET MVP covers. :)

![](https://cloud.githubusercontent.com/assets/80104/8506413/9a9dd964-21c7-11e5-9346-c94110cb1ddd.png)

To source index with the proxy, just change the url to be:

    'https://sourcelink.azurewebsites.net/Company/PrivateRepo/{0}/%var2%'

However, I recommend that you create a DNS CNAME for indexing your private code in case you wish to change the source server and host your own. You can name the subdomain anything you wish.

    'https://raw.company.com/Company/PrivateRepo/{0}/%var2%'

### Check the pdb files

You may verify that the pdb files are source indexed and you are able to download the source files using `SourceLink.exe`. Version 1.0 added authentication for `checksums --check`.

![](https://cloud.githubusercontent.com/assets/80104/8490571/17833b10-20e0-11e5-85ac-ccd99907baf0.png)

```
SourceLink.exe checksums --pdb bin/Your.pdb --check --username ctaggart --password n0tr3al
```

If you have GitHub [Two-Factor Authentication](https://help.github.com/articles/about-two-factor-authentication/) enabled, just use a [personal access token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/) for `--username`:

```
SourceLink.exe checksums --pdb bin/Your.pdb --check --username 6d2e65d6bdaeb91249a024e9201d845b5ef0beb3
```

# FAKE

[SourceLink.Fake](http://www.nuget.org/packages/SourceLink.Fake) is a tools only NuGet package that is an add-on for [FAKE - F# Make](http://fsharp.github.io/FAKE/). It is used by a lot of projects using FAKE and is includes as part of [ProjectScaffold](http://fsprojects.github.io/ProjectScaffold/). Here is the  target in its `build.fsx`:

```
Target "SourceLink" (fun _ ->
    let baseUrl = sprintf "%s/%s/{0}/%%var2%%" gitRaw project
    !! "src/**/*.??proj"
    |> Seq.iter (fun projFile ->
        let proj = VsProj.LoadRelease projFile
        SourceLink.Index proj.CompilesNotLinked proj.OutputFilePdb __SOURCE_DIRECTORY__ baseUrl
    )
)
```

### Octokit.NET example

```
Target "SourceLink" (fun _ ->
    [   "Octokit/Octokit.csproj"
        "Octokit/Octokit-netcore45.csproj"
        "Octokit/Octokit-Portable.csproj"
        "Octokit.Reactive/Octokit.Reactive.csproj" ]
    |> Seq.iter (fun pf ->
        let proj = VsProj.LoadRelease pf
        let url = "https://raw.githubusercontent.com/octokit/octokit.net/{0}/%var2%"
        SourceLink.Index proj.Compiles proj.OutputFilePdb __SOURCE_DIRECTORY__ url
    )
)
```

### pdbstr.exe is required

`pdbstr.exe` comes with Debugging Tools for Windows that is a part of the Windows 8.1 SDK. That SDK is preinstalled on build services like AppVeyor. It is also included with the `SourceLink` NuGet package that contains `SourceLink.exe`. If you install `SourceLink` using Chocolatey, `SourceLink.Fake` will [find it](https://github.com/ctaggart/SourceLink/blob/master/SourceLink/Pdbstr.fs#L9-L10).

# SourceLink.exe

SourceLink.exe is distributed through a NuGet package available in both [the NuGet Gallery](https://www.nuget.org/packages/SourceLink) and [the Chocolatey Gallery](https://chocolatey.org/packages/SourceLink). The simplest way to get SourceLink.exe is by using Chocolatey.

To install Chocolatey using PowerShell as Administrator:

    iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))

Then install SourceLink:

    choco install SourceLink

With SourceLink.exe installed, simply run it to see the commands available:

![SourceLink.exe help](https://cloud.githubusercontent.com/assets/80104/6773015/2f6eda22-d0c7-11e4-8ffa-b92f2f1db099.png)

## Index

The `index` command is the most important one. Typical usage looks like this:

![SourceLink.exe index LibGit2Sharp](https://cloud.githubusercontent.com/assets/80104/6771122/f520d570-d092-11e4-9d53-d2430b7bb36c.png)

You can see what each option is by pulling up the help for the command:

![SourceLink.exe index LibGit2Sharp](https://cloud.githubusercontent.com/assets/80104/6771131/5d520c90-d093-11e4-99e7-d3672d0f6e3d.png)

The project file is used to get a list of source files and the pdb file to index. A couple of files are excluded from being indexed since they are modified at build time. The repository root is in the parent directory. SourceLink.exe then verifies that the checksums stored in the pdb file and calculated from the files in the working directory match the checksums stored in the Git repository. That way, when Visual Studio or other debuggers download the source code, the files will match.

## Checksums

The `checksums` command can be used to print a list of all the index source files and their checksums.

![checksums](https://cloud.githubusercontent.com/assets/80104/6773188/87e38ff6-d0ca-11e4-93c5-99d05fc70295.png)

You can print the URLs instead.

![checksums urls](https://cloud.githubusercontent.com/assets/80104/6773232/d9a1fa4e-d0ca-11e4-9f9c-2a8461930cac.png)

And very important, you can check that checksums from downloading the files match what is in the pdb.

![checksums check](https://cloud.githubusercontent.com/assets/80104/6773250/4b0f2e22-d0cb-11e4-9eea-f406abc20278.png)

That covers the options in the help.

![checksums help](https://cloud.githubusercontent.com/assets/80104/6773270/e9b191b4-d0cb-11e4-88bc-be297ee7eeb3.png)
