Thanks for checking out this project! There's a lot that can be done towards making this more useful and suitable for benchmarking the GC.

## Building

### Windows

This project was primarily developed on Windows and you will probably have the best experience doing the same. As of today, only the Runner portion of the project runs on Windows - the intended workflow is for users to use the runner to collect data on Linux and then analyze the data on Windows. Perhaps in the future the analysis engine can be made cross-platform, but for today this works fine.

There is a `build.cmd` script in the root directory that will build the entire solution, but it does little more than call `msbuild`. The runner itself builds using the .NET CLI:

```
E:\GitHub\CoreGCBench\CoreGCBench.Runner>dotnet restore
log  : Restoring packages for E:\GitHub\CoreGCBench\CoreGCBench.Runner\project.json...
log  : Lock file has not changed. Skipping lock file write. Path: E:\GitHub\CoreGCBench\CoreGCBench.Runner\project.lock.json
log  : E:\GitHub\CoreGCBench\CoreGCBench.Runner\project.json
log  : Restore completed in 2169ms.

E:\GitHub\CoreGCBench\CoreGCBench.Runner>dotnet build
Project CoreGCBench.Runner (.NETCoreApp,Version=v1.0) will be compiled because inputs were modified
Compiling CoreGCBench.Runner for .NETCoreApp,Version=v1.0

Compilation succeeded.
    0 Warning(s)
    0 Error(s)

Time elapsed 00:00:01.4740681
```

From here, you can publish the application to get the runner and all of it's dependencies in a single folder:
```
E:\GitHub\CoreGCBench\CoreGCBench.Runner>dotnet publish
Publishing CoreGCBench.Runner for .NETCoreApp,Version=v1.0
Project CoreGCBench.Runner (.NETCoreApp,Version=v1.0) was previously compiled. Skipping compilation.
publish: Published to E:\GitHub\CoreGCBench\CoreGCBench.Runner\bin\Debug\netcoreapp1.0\publish
Published 1/1 projects successfully
```

The analysis portion of the project (`CoreGCBench.Analysis` and `CoreGCBench.Analysis.Runner`) builds using MSBuild and targets the Desktop CLR. Important to note is that this project depends on NuGet packages, so you will need to restore them the first time you build. I've always done this using VS - you can build from VS and it will be done automatically.

```
E:\GitHub\CoreGCBench\CoreGCBench.Analysis.Runner>msbuild /p:Configuration=Debug /p:Platform=AnyCPU CoreGCBench.Analysis.Runner.csproj
Microsoft (R) Build Engine version 14.0.25420.1
Copyright (C) Microsoft Corporation. All rights reserved.

Build started 8/16/2016 3:46:43 PM.
Project "E:\GitHub\CoreGCBench\CoreGCBench.Analysis.Runner\CoreGCBench.Analysis.Runner.csproj" on node 1 (default targe
ts).
Project "E:\GitHub\CoreGCBench\CoreGCBench.Analysis.Runner\CoreGCBench.Analysis.Runner.csproj" (1) is building "E:\GitH
ub\CoreGCBench\CoreGCBench.Analysis\CoreGCBench.Analysis.csproj" (2) on node 1 (default targets).
GenerateTargetFrameworkMonikerAttribute:

[... build spew ...]

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:00:01.74
```

#### Why does the Analysis portion have binaries checked in?

There are in fact [TraceEvent binaries](https://github.com/swgillespie/CoreGCBench/tree/master/CoreGCBench.Analysis/Dependencies) checked-in to this repo. This library depends on brand-new features of TraceEvent that have not yet been pushed to NuGet. I hope to remove these binaries from the repo as soon as these new changes propagate to NuGet.

### Linux
Only the Runner builds on Linux. It also uses the .NET CLI to build:

```
ddcloud@ddsegilles017:~/Documents/workspace/CoreGCBench/CoreGCBench.Runner$ dotnet restore
log  : Restoring packages for /home/ddcloud/Documents/workspace/CoreGCBench/CoreGCBench.Runner/project.json...
log  : Lock file has not changed. Skipping lock file write. Path: /home/ddcloud/Documents/workspace/CoreGCBench/CoreGCBench.Runner/project.lock.json
log  : /home/ddcloud/Documents/workspace/CoreGCBench/CoreGCBench.Runner/project.json
log  : Restore completed in 1428ms.
ddcloud@ddsegilles017:~/Documents/workspace/CoreGCBench/CoreGCBench.Runner$ dotnet build
Project CoreGCBench.Runner (.NETCoreApp,Version=v1.0) will be compiled because Input items removed from last build
Compiling CoreGCBench.Runner for .NETCoreApp,Version=v1.0

Compilation succeeded.
    0 Warning(s)
    0 Error(s)

Time elapsed 00:00:01.9704062
```

Just like Windows, you can publish the results to receive a folder of the application bundled with its dependencies:
```
ddcloud@ddsegilles017:~/Documents/workspace/CoreGCBench/CoreGCBench.Runner$ dotnet publish
Publishing CoreGCBench.Runner for .NETCoreApp,Version=v1.0
Project CoreGCBench.Runner (.NETCoreApp,Version=v1.0) was previously compiled. Skipping compilation.
publish: Published to /home/ddcloud/Documents/workspace/CoreGCBench/CoreGCBench.Runner/bin/Debug/netcoreapp1.0/publish
Published 1/1 projects successfully

ddcloud@ddsegilles017:~/Documents/workspace/CoreGCBench/CoreGCBench.Runner$ dotnet bin/Debug/netcoreapp1.0/publishCoreGCBench.Runner.dll --help

CoreCLR GC Benchmark test harness, by Microsoft.
This program accepts a json configuration file and uses it
to run a series of benchmarks designed to stress the CoreCLR
garbage collector.

usage: CoreGCBench.Runner [-h] [-v] [-d] [--break-on-startup] [--]
                          <configuration>

    -h, --help            Displays this message.
    -v, --verbose         Outputs additional verbose logging.
    -d, --debug           Outputs very verbose logging, useful for
                          debugging.
    --break-on-startup    Launches a debugger on startup. Useful for
                          debugging only.
    <configuration>       The configuration file to use to configure the
                          benchmark run.
```

Let me know if you run into any problems building. It shouldn't be any more complicated than simply invoking MSBuild and `dotnet`.