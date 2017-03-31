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

The MSBuild targets like [SourceLink.Create.GitHub.targets](https://github.com/ctaggart/SourceLink/blob/v2/SourceLink.Create.GitHub/SourceLink.Create.GitHub.targets) are only enabled by default to run on build environments that set either the `CI` or `BUILD_NUMBER` environment variables. This cover AppVeyor, Travis CI, Jenkins, TeamCity, and probably more. They simply set the `SourceLinkCreate` property to true. If it is set to true, your debug type must still be portable or embedded.

SourceLink.Create.GitHub will attempt to fix the line endings automatically, but SourceLink.Create.CommandLine will not. Either way, it is best to configure [line endings](https://github.com/ctaggart/SourceLink/wiki/Line-Endings). Here is how to do it each build environment.

## AppVeyor
In `appveyor.yml`:
```
init:
  - git config --global core.autocrlf input
```

## Travis CI
It is Linux, so you probably don't need to change anything.

## Jenkins
to be determined, please update me

## TeamCity
to be determined, please update me