# Overview

This page covers everything needed to get a website project up and running for build, test, packaging and publishing using quicksilver.

# Sample Project

The sample project can be found here: https://github.com/heartysoft/quicksilver-web-sample . We start off with the second commit ("Initial drop", tagged "start-here").

It's a basic ASP.NET MVC 5 + Web API 2 project. I've added a very simple nunit test.

# Checklist
These are the steps required, Details for the steps are outlined further below:

1. Add qs.bat
1. Ensure Nuget.exe is where qs.bat expects it to be.
1. Add build.fsx
1. Add NUnit.Runners to tools/ (unless nunit-console.exe is somewhere in the project).
1. Tag the repo with a v* tag. (unless specifying version=x from command line)
1. Run qs.bat

Tokenization:

1. Add Parameters.xml
1. Run qs.bat. 
1. Get ProjectName.SetParameters.xml from deploy/ProjectName/v*.zip. Place in env/ProjectName folder as QA.xml, Live.xml, etc. Set values.

CI:

1. set ciPublishRoot in build.fsx
1. Set CI server to use .\qs.bat builder=ci

# .gitignore

Ensure deploy/, out/ is ignored by source control. Ensure build/ is added to source control. 
Ensure .nuget is added to source control, unless it's in PATH for all users. 
Ensure tools/**/nunit-console.exe is in source control (or modify qs.bat to bring nunit.runners down).

# Steps 
These are the steps required with explanations. Actions to take are in bold.
### 1. Adding QuickSilver
**Add qs.bat from https://raw.githubusercontent.com/heartysoft/quicksilver/master/qs.bat to the root of your project.**

### 2. Ensure NuGet.exe
By default, quicksilver looks for NuGet.exe in ".\.nuget\Nuget.exe". If you have NuGet.exe in your PATH, and the PATHs of everybody using the project (including the build server), change the references to .\.nuget\NuGet.exe to NuGet.exe in qs.bat. If you already have NuGet.exe present as part of the projet, change qs.bat so that the correct path to NuGet.exe is specified. For example, with earlier versions of Visual Studio, enabling package restore on a solution would create a .nuget folder in the folder containing the sln file. For such projects, you would need to change qs.bat so that .\.nuget\NuGet.exe becomes .\src\[ProjectName]\.nuget\NuGet.exe. 

For this project, I'm **copying over the .nuget folder from another project. The version of nuget.exe is 2.8.3. I'm adding this folder to source control.**

If you miss this step, you'll get file not found errors.

### 3. Adding the Build
Add an standard F# build file called build.fsx. #r reference FakeLib.dll (which should be in packagesFolder/fake/tools/FakeLib.dll) and #load quicksilver.fsx (which should be in packagesFolder/quicksilver/tools/quicksilver.fsx).

**Ensure the contents of build.fsx are as follows:**

```
#r "packages/fake/tools/FakeLib.dll"
#load "packages/quicksilver/tools/quicksilver.fsx"


open Fake
open Quicksilver

//adding builder=ci on the command line will use ci publish directory.
ciPublishRoot <- @"D:\Derp\"


//if version=x is passed through command line, that's used.
//otherwise, if it's a git project, a v* tag on the current commit is used.
//specifying version explicitly here will override any other versioning mechanism in place.
//version <- Some("1.5")

//Needed if auto package restore doesn't work. Sometimes the case with BCL builds, etc.
restoreNugetPackagesTo "./packages"

Target "Default" (fun x ->
    //also, CleanDirs [...]
    CleanDir outDir                              
    //must be exact path(s)   
    buildSolutions ["MyWebAppForDeployment.sln"] 
    //list of glob patterns to test with nunit. Requires nunit.runners to be installed in a subdirectory.
    testWithNUnit [@"**\bin\@buildMode@\*Tests.dll"]
    //Glob patterns for websites to create quicksilver packages for.
    packageQuicksilverWebsites [@"**\MyWebAppForDeployment.csproj"]
)


RunTargetOrDefault "Default"
```

This is an Fake build file. Let's go through what it's doing here:

* Some nuget packages need restoring prior to build (even with package restore). A symptom of this is a build failing first time saying that the build restored packages and an additional build is required. This is common with BCL build nuget packages. If such packages are used, the restoreNugetPackagesTo line is required. Otherwise it can be omitted.
* The buildSolutions bit identifies solutions to build. You can build multiple solutions (if so, use ["A.sln"; "B.sln"] as the solutions parameter). The path has to be fully specified from the root. Globs are intentionally disallowed here.
* The nunit bit is giving a list of glob patterns that identify nunit projects. ** represents anything, including nested folders. Be careful with the glob pattern. Often, dlls in obj folders get added by mistake. As such, having bin in the path helps.
* The websites bit identifies a list of website csproj files which will be packaged up and published. (Packaging only happens on commits with v* tags; the tags need not be annotated.)

### 4. NUnit
nunit-console.exe is used to run the tests. It can be anywhere in the solution. If it's already in the project, no further action is necessary. **Otherwise run the following to add the nunit runner to the tools folder:**

```
.\.nuget\NuGet.exe install NUnit.Runners -OutputDirectory tools/
```

I usually add this to source control. If you don't want that, then add the previous command to qs.bat so that it also pulls down the runner if needed.

### 5. Tag the Repo
**Tag the repo by running:**
```
git tag v0.0.1-alpha
```

It can be a local tag for now (i.e. no need to push the tag). 

### 6. Run the Build
**Run the build by running:**
```
.\qs.bat
```

This should create a deployable package in deploy/MyWebsite/v0.0.1-alpha.zip.

## Tokenization
Note: MSDeploy tokenization is different from web.config transforms. 

We now have a web project built, test and packaged up. We need a way of providing configuration parameters for different environments. The steps to do this are given below:

### 1. Parameters.xml
**Add a file called Parameters.xml to the root of the project (i.e. .csproj, not solution) for the website.** It's build action should be none, and copy to output should be false. i.e., it's not needed in the project at runtime. The file declares parameters that are to be replaced during deployment. 

Connection strings are automatically considered to be parameters that will be set at deployment time. Other parameters like app settings need declaring. Only declare settings that will vary from environment to environment.

As an example, the sample website has a setting called MyMessage, who's value is displayed in the home page. To enable this parameter for tokenization, my Parameters.xml looks like the following:

```
<?xml version="1.0" encoding="utf-8" ?>
<parameters>
  <parameter name="My Message" description="Please provide a value for My Message" defaultValue="Unspecified" tags="Messages">
    <parameterEntry kind="XmlFile" scope="\\web.config$" match="/configuration/appSettings/add[@key='MyMessage']/@value" />
  </parameter>
</parameters>
```

These parameters are expected to be set at deployment time. If an admin imports the msdeploy package, they will get a GUI where they can set parameters. Things like description, etc. are needed for that GUI. For our purposes, we don't care about the descriptions that much. The parameterEntry is interesting though. If represents an XPath to match the target setting. The above entry says find an entry in configuration->appsettings that is of type add and has key=MyMessage. Set its "value" attribute to the value of this parameter. If the target attribute was "url", then you would specify match="path/to/setting[@targetAttr='theKey']/@url. If you're looking to set the content (as opposed to an attribute), use text(). For example, if you had a setting like:

```
<mySection>
  <myTargets>
    <target name='foo'>myValue</target>
  </myTargets>
</mySection>
```

And you wanted to replace myValue, the match would be the following:

/configuration/mySection/myTargets/target[@name='foo']/text()

For additional usage, check http://blogs.msdn.com/b/spike/archive/2012/10/12/using-msdeploy-to-update-and-remove-sections-in-web-config-a-simple-example.aspx 

### 2. Get Tokenization Template
Run the build again (make sure the commit has a v* tag).

```
.\qs.bat
```
This will generate deploy/MyWebsite/v0.0.1-alpha.zip. Extract the zip. You'll see a file called MyWebsite.SetParameters.xml. Create a folder called env/MyWebsite in the root, and paste this file as QA.xml, Live.xml or any other EnvironmentName.xml. These are the files that will hold the settings for various environments. 

It's not strictly necessary to run the build to get the template. You can hand create it if you want. In myt experience, having the template generated reduces the chance of errors.

### 3. Set Tokenization Values
Edit the environment xml files in env/projectName to have the correct values. For example, here's my root/env/MyWebsite/QA.xml after editing:

```
<?xml version="1.0" encoding="utf-8"?>
<parameters>
  <setParameter name="IIS Web Application Name" value="MyWebsite" />
  <setParameter name="My Message" value="Hello, from QA" />
  <setParameter name="DefaultConnection-Web.config Connection String" value="Data Source=(LocalDb)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\aspnet-MyWebsite-20150308103027.mdf;Initial Catalog=aspnet-MyWebsite-20150308103027;Integrated Security=True" />
</parameters>
```

These files will get packaged up in the deployment zip on build. If there is any sensitive information that shouldn't be in the project source repository, don't have the file for that environment in the env folder. Instead, add in the file by some other means at deployment time.

Run qs.bat again to ensure that the zip contains the environment files. You now have everything set up for tokenization.

# CI
The deployables are currently places in deploy/ProjectName/v*.zip. You can run this on the CI server, and it'll have the same results. Quite often, deployables need to be stored in some artifact repository. Quicksilver has built in support for this. 

### 1. Specify publish folder
Ensure ciPublishRoot is set (it's mutable).

The ciPublishRoot can be a local folder, or a network share. A folder [ProjectName] will be created if it doesn't exist. 

### 2. Set CI Build Task
Create a CI job with your CI server. The command to run is:

```
.\qs.bat builder=ci
```
If you're not using git tag versioning, you can specify the version with version=x on the call to qs.bat, where x is the desired version.

Advanced: You can pass any additional Fake parameters to the build. Any parameters to qs.bat are forwarded to Fake.

That's it. You're all set up to create deployables. Follow the page on deploying websites for how to deploy the created packages at https://github.com/heartysoft/quicksilver/wiki/Website-Project-Deployment .

# Note
* Only v* tags get packaged and published. Some CI servers can't easily detect addition of new tags to existing commits. For such servers, you'll need to create a new commit for each packaging.
* Remember to git push [origin master] --tags. Otherwise, your tags won't go up. A simple push isn't enough.
* I've deleted the v0.0.1-alpha tag via git tag -d v0.0.1-alpha, and recreated it on the third commit with everything in it. Since tags are local until pushed, you can add a v* tag an experiment locally, and delete / reassign it as you see fit.