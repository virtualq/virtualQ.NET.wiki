## Installation

### Install with NuGet package manager

1. Download the latest [command line version](https://dist.nuget.org/index.html).

2. Open a command prompt

```
nuget install virtualQ.API.virtualQNetClient
```
<br>
 
### To package a new version with nuget

In the project folder, edit the file `VirtualQNet.nuspec` and run the following command: 

```
nuget pack VirtualQNet.csproj -Prop Configuration=Release
```

Then upload the package [here](https://www.nuget.org/packages/manage/upload).

<br>

