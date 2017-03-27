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