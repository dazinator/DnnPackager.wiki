** This is for DnnPackager v2 and onwards. Things were handled slightly differently in v1 **

DnnPackager adds a "Solution.Nuspec" file to your Solution that looks like this:

```xml
<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://schemas.microsoft.com/packaging/2010/07/nuspec.xsd">
  <metadata>
    <id>DotNetNuke.SolutionPackages.MySuperModule</id>
    <title>MySuperModule DotNetNuke Solution Packages</title>
    <!--DT: Don't worry about modifying the version number here, the version number from the DNN manifest file is used during package compilation.-->
    <version>0.0.1</version>
    <authors>Darrell Tunnell</authors>
    <owners>Darrell Tunnell</owners>
    <licenseUrl>https://github.com/dazinator/DnnPackager</licenseUrl>
    <projectUrl>https://github.com/dazinator/DnnPackager</projectUrl>
    <requireLicenseAcceptance>false</requireLicenseAcceptance>
    <description>Contains the MySuperModule solution packages</description>
  </metadata>
  <files>
    <!--This should be updated to reflect the output path of your module install zip-->
    <file src="\*.zip" target="Content" />
  </files>
</package>

```

All you need to do is add to the `files` section, the paths to your module installation zips for each module you want to include in the NuGet package.

```
 <files>
    <!--This should be updated to reflect the output path of your module install zip-->
    <file src="\MySuperModule\bin\release\MySuperModule.zip" target="Content" />
    <file src="\MyOtherModule\bin\release\MyOtherModule.zip" target="Content" />
  </files>
```

Then when you want to produce the NuGet package, call [`NuGet.exe Pack` command](https://docs.nuget.org/consume/command-line-reference#pack-command) on the NuSpec file.

This will produce you a NuGet package containing all of your installation zips for you to put on whatever nuget feed you want.