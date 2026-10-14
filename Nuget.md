### Change default NuGet package cache

`dotnet nuget locals all --list`

[https://learn.microsoft.com/zh-cn/nuget/consume-packages/managing-the-global-packages-and-cache-folders#viewing-folder-locations](https://learn.microsoft.com/zh-cn/nuget/consume-packages/managing-the-global-packages-and-cache-folders#viewing-folder-locations)

```xml
  <config>
  	<add key="globalPackagesFolder" value="D:\Nuget\.nuget\packages" />
  </config>
```

### Central Package Management

https://learn.microsoft.com/zh-cn/nuget/consume-packages/central-package-management 

https://devblogs.microsoft.com/nuget/introducing-central-package-management/

### Multiple Target Frameworks

* Without CPM

```xml
  <TargetFrameworks>net6.0;net8.0</TargetFrameworks>

  <ItemGroup Condition="'$(TargetFramework)' == 'net6.0'">
  	<PackageReference Include="Microsoft.Extensions.xxx" Version="6.0.32" />
  </ItemGroup>
	
  <ItemGroup Condition="'$(TargetFramework)' == 'net8.0'">
    <PackageReference Include="Microsoft.Extensions.xxx" Version="8.0.7" />
  </ItemGroup>
```

* With CPM

```xml
 <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
```
V1:
```xml
    <PackageVersion Include="Microsoft.Extensions.xxx">
      <Version Condition="'$(TargetFramework)' == 'net6.0'">6.0.32</Version>
      <Version Condition="'$(TargetFramework)' == 'net8.0'">8.0.7</Version>
    </PackageVersion>
```
V2:
```xml
  <PropertyGroup>
    <MSDotOldVer>9.0.21</MSDotOldVer>
    <MSDotNewVer>10.0.13</MSDotNewVer>
  </PropertyGroup>

  <ItemGroup Condition="$(TargetFramework.StartsWith('net9'))">
    <PackageVersion Include="Microsoft.Extensions.DependencyInjection.Abstractions" Version="$(MSDotOldVer)" />
  </ItemGroup>
  <ItemGroup Condition="$(TargetFramework.StartsWith('net10'))">
    <PackageVersion Include="Microsoft.Extensions.DependencyInjection.Abstractions" Version="$(MSDotNewVer)" />
  </ItemGroup>
```

### NET Framework nuget pack

https://learn.microsoft.com/zh-cn/visualstudio/ide/reference/command-prompt-powershell

https://learn.microsoft.com/zh-cn/nuget/consume-packages/migrate-packages-config-to-package-reference

https://learn.microsoft.com/zh-cn/nuget/create-packages/creating-a-package-msbuild

```bat

@echo off
 
:: 设置包ID
set pack_id=MyPackage
:: 修改并确认打包版本
set pack_ver=1.0.0
 
set pack_name=%pack_id%.%pack_ver%.nupkg
echo Target Nuget package is %pack_name%
 
set api_key=xxx
set manage_uri=https://nuget.xxx.com/v3/index.json
set nuget_dir=%cd%
 
:: echo %nuget_dir%
 
cd ..
set proj_dir=%cd%
:: echo %proj_dir%
cd %nuget_dir%
:: echo %cd%
 
::本地打包
 
echo PACK
msbuild %proj_dir%\%pack_id%.csproj -t:pack -p:Configuration=Release;PackageOutputPath=%nuget_dir%
 
::上传
 
echo UPLOAD
if exist %pack_name% (
    dotnet nuget push %pack_name% -k %api_key% -s %manage_uri%
) else (
    echo "Target Nuget package %pack_name% not found"
)

pause

```

### Nuget delete

```bat

@echo off

set pack_id=MyPackage
set api_key=xxx
set manage_uri=https://xxx.com/v3/index.json
set pack_vers=1.0.0,1.0.1

for %%v in (%pack_vers%) do (
   dotnet nuget delete %pack_id% %%v --non-interactive -k %api_key% -s %manage_uri%
)

pause

```