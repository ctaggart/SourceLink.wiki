Please see the [dotnet-sourcelink](https://github.com/ctaggart/SourceLink#dotnet-sourcelink) section in the readme first. This adds additional information.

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