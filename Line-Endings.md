Both the Visual Studio debugger as of 15.4 2017-10 and the and `dotnet sourcelink test` as of 2.7.3 2017-12 tooling [now support](https://github.com/ctaggart/SourceLink/releases/tag/2.7.3) checking different line endings, so this very common problem is much less so.


***

The source files downloaded from the source code repository must match exactly what was compiled. This includes the line endings. The checksums of the files that the compiler uses are stored in the `pdb`. A `.gitattributes` file should be used and when it is, line endings stored in git will always be `lf` (line feed).

SourceLink v2 will automatically change your line ending to `lf` if that makes the checksums match. This option can be turned off by settings the MSBuild property `SourceLinkNoAutoLF` to `true`.

### Windows defaults to core.autocrlf=true
Compiling files with `crlf` (carriage return, line feed) line endings will not work with source linking. This is because the if the source file has `crlf` and then the debugger downloads a file with `lf` the checksums will not match.

### Use core.autocrlf=input
```
git clone https://github.com/ctaggart/sourcelink-test.git -c core.autocrlf=input
```

On Windows build servers like AppVeyor, you can configure it before a clone is done. The recommended approach for [for AppVeyor](https://github.com/fsprojects/ProjectScaffold/blob/master/appveyor.yml#L1-L2) shows:
```
init:
  - git config --global core.autocrlf input
```

Another approach is to default your line endings to `lf`. This only works when `core.autocrlf` is unset. If the build server has `core.autocrlf=true`, this does not work. If you would like to try this approach, you can set `eol=lf` for the source files in `.gitattributes`:
```
    *.cs eol=lf
    *.fs eol=lf
```
You will also need to [normalize your line endings](http://stackoverflow.com/a/15646791/23059) in the repository with this approach.

# Build Environments

## AppVeyor
In `appveyor.yml`:
```
init:
  - git config --global core.autocrlf input
```