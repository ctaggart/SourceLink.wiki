# SourceLink: Source Code On Demand

SourceLink v2 has been designed as a set of [DotNet command-line interface extensions](https://docs.microsoft.com/en-us/dotnet/articles/core/tools/extensibility#per-project-based-extensibility) that are wrapped by a set of [MSBuild packages](https://docs.microsoft.com/en-us/nuget/create-packages/creating-a-package#including-msbuild-props-and-targets-in-a-package).

The compilers shipping with Visual Studio 2017 and with the DotNet SDKs support a new `/sourcelink` option. Here is the help for the latest C# compiler:

```
/sourcelink:<file>            Source link info to embed into Portable PDB.
```

SourceLink version 1 automates [source indexing](http://msdn.microsoft.com/en-us/library/windows/hardware/ff556898.aspx) for Windows PDB files. It enables the source control management system to be the [source server](http://msdn.microsoft.com/en-us/library/windows/desktop/ms680641.aspx) by updating the pdb files with a source index of https links to the SCM. Access to the source code is controlled by the SCM.

## Version 2
Please see the [readme](https://github.com/ctaggart/SourceLink) for a brief introduction to version 2.

  The first tools to highlight is `dotnet

### dotnet-sourcelink
[![dotnet-sourcelink NuGet Status](http://img.shields.io/nuget/v/dotnet-sourcelink.svg?style=flat)](https://www.nuget.org/packages/dotnet-sourcelink/) dotnet-sourcelink is the first one to hightlight. It is a DotNet CLI extension that can be used to test the Portable PDB to ensure that the source link works. It can be installed, simply by adding a reference in your project file.
``` xml
<DotNetCliToolReference Include="dotnet-sourcelink-git" Version="2.0.0-*" />
```
You can then run `dotnet sourcelink` in the project directory to view the options:
```
PS C:\Users\camer\cs\sourcelink-test\src\ClassLibrary1> dotnet sourcelink
SourceLink 2.0.0-b364
Source Code On Demand

Usage:  [options] [command]

Options:
  -h|--help  Show help information

Commands:
  print-documents  print the documents stored in the Portable PDB file
  print-json       print the Source Link JSON stored in the Portable PDB file
  print-urls       print the URLs for each document based on the Source Link JSON
  test             test each URL and verify that the checksums from the Portable PDB match
```
```
PS C:\Users\camer\cs\sourcelink-test\src\ClassLibrary1> dotnet sourcelink print-documents "obj\Debug\netstandard1.4\ClassLibrary1.pdb"
4dceb9b1cc934a16f10e766eab0497ef1d18fde0 sha1 csharp C:\Users\camer\cs\sourcelink-test\src\ClassLibrary1\Class1.cs

PS C:\Users\camer\cs\sourcelink-test\src\ClassLibrary1> dotnet sourcelink print-json "obj\Debug\netstandard1.4\ClassLibrary1.pdb"
{"documents":{"C:\\Users\\camer\\cs\\sourcelink-test\\*":"https://raw.githubusercontent.com/stffabi/sourcelink-test/3c004102c7a0784c38007e48a0bedfb91a9339e4/*"}}

PS C:\Users\camer\cs\sourcelink-test\src\ClassLibrary1> dotnet sourcelink print-urls "obj\Debug\netstandard1.4\ClassLibrary1.pdb"
4dceb9b1cc934a16f10e766eab0497ef1d18fde0 sha1 csharp C:\Users\camer\cs\sourcelink-test\src\ClassLibrary1\Class1.cs
https://raw.githubusercontent.com/stffabi/sourcelink-test/3c004102c7a0784c38007e48a0bedfb91a9339e4/src/ClassLibrary1/Class1.cs

PS C:\Users\camer\cs\sourcelink-test\src\ClassLibrary1> dotnet sourcelink test "obj\Debug\netstandard1.4\ClassLibrary1.pdb"
sourcelink test passed
```

## Version 1

SourceLink v1 is distributed a couple of ways:

[![SourceLink.Fake NuGet Status](http://img.shields.io/nuget/v/SourceLink.Fake.svg?style=flat)](https://www.nuget.org/packages/SourceLink.Fake/) [SourceLink.Fake](https://github.com/ctaggart/SourceLink/wiki/FAKE) is a component for the FAKE - F# Make

[![SourceLink.exe NuGet Status](http://img.shields.io/nuget/v/SourceLink.svg?style=flat)](https://www.nuget.org/packages/SourceLink/) [SourceLink.exe](https://github.com/ctaggart/SourceLink/wiki/SourceLink.exe) is an executable that may be installed using Chocolatey 

SourceLink v1 info can be found here:
* [FAKE](https://raw.githubusercontent.com/stffabi/sourcelink-test/3c004102c7a0784c38007e48a0bedfb91a9339e4/src/ClassLibrary1/Class1.cs)
* [SourceLink.exe](https://github.com/ctaggart/SourceLink/wiki/FAKE)