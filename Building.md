

This tutorial suppose you have a basic understanding of what a terminal is

1. Download a package manager

windows : [chocolatey](https://chocolatey.org)
macos : [homebrew](https://brew.sh)
linux : you are probably aware of what a package manager is


2. Use you package manager to install some stuff

```bash
mac/win install [library_name]
brew/choco install llvm
brew/choco install cmake
brew/choco install git
```

3. Install some more libraries

For windows, you will need to [install visual studio community](https://visualstudio.microsoft.com/vs/community/), altough we won't use it, it downloads some needed librairies
same for macos with xcode

4. install [visual studio code](https://code.visualstudio.com)

5. Clone the github

```bash
git clone [repo url]
```

6. Prepare the project in vscode

Open the vscode project at the root of the repo, it will recommend extensions to you, download them, close and reopen the project, the cmake extension should show a pop-up asking you to choose your compiler, take clang++ / clang.

7. Download the juce lib by updating the submodules

Use this line in the project folder
```bash
git submodule update --init --recursive
```

8. Prepare Cmake

Open the command palette with cmd+shift+p or control+shift+p, type `cmake variant`, choose the proposition named "Cmake : Select Variant", select "Release"

9. Build

Reopen the command pallette and type `cmake build`. It should take some time to build, it might fail at the end if you don't have enough permission for the vst to be copied in your system file, but you can find the vst3 in the build folder anyway, and move it yourself (`/build/src/[project_name]_artefact/Release/VST3`)

The standard folder for vst3 are :

win: `Program Files/Common Files/VST3`
mac: `/Library/Audio/Plug-ins/VST3`

Feel free to reach me for help !