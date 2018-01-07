See the [v1 page](https://github.com/ctaggart/SourceLink/wiki/SourceLink-v1#fake) for `SourceLink.Fake` information.

For SourceLink v2, you may want to run `dotnet sourelink test` on each nupkg created by your build. [Argu's build](https://github.com/fsprojects/Argu/blob/10b0b1ba251eb340335633e5ff2a965ec6e50319/build.fsx#L131-L138) is a good example of doing this:

``` fs
Target "sourcelink.test" (fun _ ->
    !! (sprintf "%s/*.nupkg" artifacts)
    |> Seq.iter (fun nupkg ->
        DotNetCli.RunCommand
            (fun p -> { p with WorkingDir = __SOURCE_DIRECTORY__ @@ "tests" @@ "Argu.Core.Tests" } )
            (sprintf "sourcelink test %s" nupkg)
    )
)
```