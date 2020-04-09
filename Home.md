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

[zak hint:]   
- Locally VirtualQNet.csproj and VirtualQNet.sln are not in same folder so you will have to add complete path of VirtualQNet.csproj like "C:\Users\Zeeshan\Documents\GitHub\virtualQ.NET\VirtualQNet\VirtualQNet.csproj"  
- Also sometime while running following command Package Manager (PM) is unable to find packages. so paste all packages in the folder where VirtualQNet.csproj exists. git won;t pick package paste on this path as i have already added this path for packages in .ignore file. Also you can try changing "..\..\" path of .csproj file so it can pick up proper packages

```
nuget pack VirtualQNet.csproj -Prop Configuration=Release
```

Then upload the package [here](https://www.nuget.org/packages/manage/upload).

<br>  
  
  
You can find nuget packge here: https://www.nuget.org/packages/virtualQ.API.virtualQNetClient/

