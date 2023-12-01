## Installation
### For .NET apps
Syllabore is available as a NuGet package. You can install it from your [NuGet package manager in Visual Studio](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-visual-studio) (search for "Syllabore") or by running the following command in your NuGet package manager console:
```
Install-Package Syllabore
```

### For Godot games
Edit your ```.csproj``` file and add a ```PackageReference``` to Syllabore. Your file should look something like this:
```xml
<Project Sdk="Godot.NET.Sdk/4.0.1">
  ...
  <ItemGroup>
    <PackageReference Include="Syllabore" Version="2.0.2" />
  </ItemGroup>
  ...
</Project>
```