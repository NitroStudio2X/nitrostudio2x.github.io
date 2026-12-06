# Compiling Nitro Studio 2X
Nitro Studio 2X is a project made up of different modules and repositories. The projects themselves use 2 different Frameworks, both compatible with each other.

## Pre-Requisites
Nitro Studio 2X requires the following installed on your computer before compiling:
* Both the [.NET Core 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and [.NET Core 9.0](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) Frameworks.
* Git

If you are editing the code of Nitro Studio 2X, we recommend you use either [Visual Studio Code](https://code.visualstudio.com/), or [Visual Studio 2026](https://visualstudio.microsoft.com/) (Windows Only). Both of these are free.

## 1. Getting Started
To get started, you need to clone the Git Repository. You should open your command-line terminal/prompt on your operating system, and clone the repository by running the command below.

```batch
git clone https://github.com/NitroStudio2X/NitroStudio2X
```
----
Once you have created the folder, you should navigate into it.

```batch
cd .\NitroStudio2X
```
----
Now, we need to clone GotaSoundIO, GotaSequenceLib, and GotaSoundBank into the existing Nitro Studio 2X repository on your computer. To do this, you should run:
```batch
git clone https://github.com/NitroStudio2X/GotaSoundIO &&
git clone https://github.com/NitroStudio2X/GotaSequenceLib &&
git clone https://github.com/NitroStudio2X/GotaSoundBank
```
----
Your repository is now prepared and ready for compiling.

## 2. Compiling on Visual Studio Code
**Note:** When compiling on Visual Studio Code, please note that the WinForms version ``Nitro Studio 2X - WinForms`` will only run if you are on a Windows Operating System, or use Wine. We are currently working on a Cross-Platform version, with more information To Be Released.

You should be in the root folder of the repository. To start with, you need to run several commands to ensure that the NuGet packages have been restored successfully. Run the following command:
```batch
dotnet restore
```
----
Once this has run, you are able to build as your NuGet Restoring has completed. Run:
```batch
dotnet build
```

By default, the output executables will be stored in ``.\Nitro Studio 2X - WinForms\bin\Debug`` for the Debug Release of Winforms, and ``.\Nitro Studio 2X - Eto\bin\Debug`` for the Debug Release of Eto.
