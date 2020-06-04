## Visual Studio 2019

The CDP4-IME is developed using Visual Studio 2019. The project files however are still using the Visual Studio 2015 csproj format.

> An upgrade to VS2019 project format is part of the [[Roadmap]]

## Nuget

Nuget is used to manage the CDP4-IME dependencies. These dependencies are available on [[nuget.org|https://www.nuget.org]]. The [CDP4-SDK](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition), which is the foundation of the CDP4-IME is available on nuget as well.

## DevExpress

**Note 1: Solution will not build without configuring DevExpress NuGet feed.**

**Note 2: DevExpress NuGet packages do not provide design time editing capability in Visual Studio. In order to work with DevExpress in Wpf, you need to have the DevExpress Component libraries installed localy as well via the regular installer method.**

DevExpress is a commercial offering of UI controls. The CDP4-IME makes use of the [DevExpress WPF UI Controls](https://www.devexpress.com/Products/NET/Controls/WPF/).

Although, you need to add your devexpress nuget feed to your global (not solution!) Sources.

- Get your nuget feed url from your account on [DevExpress.com](https://www.devexpress.com)
- Find your global NuGet.Config here => %AppData%\Roaming\NuGet
- Add the devepress package source.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
    <add key="devexpress" value="https://nuget.devexpress.com/YOURTOKEN/api" protocolVersion="3" />
  </packageSources>
</configuration>
```
