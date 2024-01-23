# How to compile LethalMenu from GitHub Repo

## Prerequisites
* [Visual Studio](https://visualstudio.microsoft.com/vs/)
* [Harmony](https://github.com/pardeike/Harmony/releases/tag/v2.2.2.0) - Use the one from net475 folder
* [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json/releases/tag/13.0.3) - Use the one from the net45 folder
* [.NET Framework 4.7.2](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net472)
* [.Net 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

## Cloning The Repo

Open VS and click on clone a repository in the top right

<img src="https://github.com/IcyRelic/LethalMenu/assets/1262507/f8f9d65e-ff83-4a96-8374-b5e641de6c6c" width="600" />

Enter the repository location as https://github.com/IcyRelic/LethalMenu.git and click clone

<img src="https://github.com/IcyRelic/LethalMenu/assets/1262507/a0b997e9-a927-426b-be97-d0a141b0cf03" width="600" />

## Adding the Dependencies
* Copy 0Harmony.dll and Newtonsoft.Json.dll into the Resources folder
* Create a folder in the Resources named BaseGame
* Copy all your game dlls into that directory

## Building the dll
![image](https://github.com/IcyRelic/LethalMenu/assets/1262507/c8c2d0ba-6aba-4c10-978d-3ba0f82fa65b)

## Finished
You can now take the compiled dll and replace your old dll in your LethalMenu folder

# Tutorial Video
[https://www.youtube.com/watch?v=-9j_okrjaq0](https://www.youtube.com/watch?v=-9j_okrjaq0)