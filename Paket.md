Here is how to use [Paket](https://fsprojects.github.io/Paket/) as your dependency manager with SourceLink.

Instead of this `PackageReference`:
``` xml
<PackageReference Include="SourceLink.Create.CommandLine" Version="2.7.4" PrivateAssets="All" />
```

You can add this to your `paket.dependencies` like we did [for Argu](https://github.com/fsprojects/Argu/blob/10b0b1ba251eb340335633e5ff2a965ec6e50319/paket.dependencies#L13).
```
nuget SourceLink.Create.CommandLine copy_local: true
```
Add the reference in `paket.references` for any project that you want to enable source link for.

If you want to be able to run `dotnet sourcelink test`, you also need to [add this](https://github.com/fsprojects/Argu/blob/10b0b1ba251eb340335633e5ff2a965ec6e50319/paket.dependencies#L14):
```
clitool dotnet-sourcelink framework: netcoreapp2.0
```
The `framework` isn't required, but it prevents paket from pulling in all of the `netcoreapp1.0` dependencies too. Add the reference in `paket.references` to any project so that you can run `dotnet sourcelink` from that project folder. See the [FAKE page](FAKE) if you want to automatically run the tests from a FAKE build script.

## Embedding Paket Files

If you are using `SourceLink.Create.CommandLine` and [Paket](https://fsprojects.github.io/Paket/)'s support for including source code that is not in your repository, you can embed those files in the pdb with:
``` xml
<PackageReference Include="SourceLink.Embed.PaketFiles" Version="2.7.4" PrivateAssets="all" />
```