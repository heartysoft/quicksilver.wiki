# Overview

This page covers everything needed to get a website project up and running for build, test, packaging and publishing using quicksilver.

# Sample Project

The sample project can be found here: https://github.com/heartysoft/quicksilver-web-sample . We start off with the second commit ("Initial drop", tagged "start-here").

It's a basic ASP.NET MVC 5 + Web API 2 project. I've added a very simple nunit test.

# Steps 
These are the steps required with explanations. Actions to take are in bold.
### Adding QuickSilver
**Add qs.bat from https://raw.githubusercontent.com/heartysoft/quicksilver/master/qs.bat to the root of your project.**

### Ensure NuGet.exe
By default, quicksilver looks for NuGet.exe in ".\.nuget\Nuget.exe". If you have NuGet.exe in your PATH, and the PATHs of everybody using the project (including the build server), change the references to .\.nuget\NuGet.exe to NuGet.exe in qs.bat. If you already have NuGet.exe present as part of the projet, change qs.bat so that the correct path to NuGet.exe is specified. For example, with earlier versions of Visual Studio, enabling package restore on a solution would create a .nuget folder in the folder containing the sln file. For such projects, you would need to change qs.bat so that .\.nuget\NuGet.exe becomes .\src\[ProjectName]\.nuget\NuGet.exe. 

For this project, I'm **copying over the .nuget folder from another project. The version of nuget.exe is 2.8.3. I'm adding this folder to source control.**

If you miss this step, you'll get file not found errors.

### Adding the Build Config
Add a folder called "build" in the root. Make sure this folder is not ignored. Add a file called config.fsx in the builder folder. This will be the declarative config file providing inputs to quicksilver. As a starting point, ensure the file has the contents from https://raw.githubusercontent.com/heartysoft/quicksilver/master/qs.bat .

**Ensure the contents of build/config.fsx are as follows:**

```
#load "../.quicksilver/QuickSilver/tools/settings.fsx"
open QuickSilver

let settings = 
    settings 
    |> build (fun p -> 
        {p with solutions = ["src\MyWebsite\MyWebsite.sln"]; restorePackagesPriorToBuild = true}
    )
    |> nunit (fun p ->
        {p with nunitTests = [@"**\bin\@buildMode@\*Tests.dll"]}
    )
    |> websites (fun p ->
        {p with projFiles = [@"**\MyWebsite.csproj"]}
    )
```

This is an F# script file. It takes in default settings, and adds to it. Let's go through what it's doing here:

* The build bit identifies solutions to build. You can build multiple solutions (if so, use ["A.sln"; "B.sln"] as the solutions parameter). The path has to be fully specified from the root. Globs are intentionally disallowed here.
* Some nuget packages need restoring prior to build (even with package restore). A symptom of this is a build failing first time saying that the build restored packages and an additional build is required. This is common with BCL build nuget packages. If such packages are used, the restorePackagesPriorToBuild = true is required. Otherwise it can be omitted.
* The nunit bit is giving a list of glob patterns that identify nunit projects. ** represents anything, including nested folders.
* The websites bit identifies a list of website csproj files which will be packaged up and published. (Packaging only happens on commits with v* tags; the tags need not be annotated.)

### NUnit
nunit-console.exe is used to run the tests. It can be anywhere in the solution. If it's already in the project, no further action is necessary. **Otherwise run the following to add the nunit runner to the tools folder:**

```
.\.nuget\NuGet.exe install NUnit.Runners -OutputDirectory tools/
```

I usually add this to source control. If you don't want that, then add the previous command to qs.bat so that it also pulls down the runner if needed.

### Tag the Repo
**Tag the repo by running:**
```
git tag v0.0.1-alpha
```

It can be a local tag for now (i.e. no need to push the tag). 

### Run the Build
**Run the build by running:**
```
.\qs.bat
```

This should create a deployable package in deploy/MyWebsite/v0.0.1-alpha.