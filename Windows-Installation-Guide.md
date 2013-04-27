Please note that there is **no official YCM support for Windows**, so don't complain if these instructions don't work for you. You are encouraged to improve this Wiki page and send pull requests that improve Windows support, but **DON'T** create issues on the tracker asking for Windows-related code changes or docs.

Before starting this installation procedure, it's _critically_ important that you understand that the architecture (`x86` vs `x86-64`) that you build `ycm_core.pyd` for has to match the architecture of the `python27.dll` on your system _and_ the architecture of the Vim binary you will be running. All three need to match, otherwise things won't work.

# Instructions for 64-bit

Here's a sequence of steps that worked on Windows 7 x64. These instructions build YCM **without** semantic support for C-family languages.

1. Install [Visual Studio 2012 Express for Windows Desktop][vse].
2. [Download Python 2.7 x86-64 for Windows][python-dl].
3. Compile own copy of Vim so it meets YCM's minimum Vim version requirement (which is Vim 7.3.584); see the [relevant Vim docs][vim-msvc] for more details. Compile Vim for `x86-64`. **IMPORTANT:** You need to have a 64-bit build of Vim for YCM to work. [Haroogan][x64vim] has 64-bit builds for patch level 7.3.761 that are confirmed working.
4. [Install CMake][cmake].
5. [Install Vundle][vundle-win].
6. Install YCM with Vundle.
7. Create a build directory and `cd` into it.
8. Run `cmake -G "Visual Studio 11 Win64" . <USERFOLDER>/.vim/bundle/YouCompleteme/cpp`
    * If it fails by saying that Python could not be found, then do the following:
        1. Delete _everything_ in your build directory first.
        2. Use the above cmake command, but add the following two flags after the "Visual Studio 11" part: `-DPYTHON_INCLUDE_DIR=C:/Python27/include -DPYTHON_LIBRARY=C:/Windows/System32/python27.dll`. You may need to change those paths, depending on what Python architecture you installed. You'll possibly want to change `System32` to `SysWOW64` if you installed Python 2.7 x86.
9. Open the SLN file in VS2012, change to Release mode (`Build -> Config Manager -> Active Solution Config -> Release` in VS2012) and build **just** the `ycm_core` project by right clicking on it in the Solution Explorer and choosing `Project Only -> Build Only ycm_core`. You'll probably see tons of warnings during the build; ignore them. If you get the error about `..\BoostParts\Release\BoostParts.lib` missing, build `BoostParts` first using the same right click menu, then build `ycm_core` again. The build product will be a `ycm_core.pyd` in your `YouCompleteMe/python` folder. 
    * You can also build it from the command line with `msbuild` (Normally located in `C:\Windows\Microsoft.NET\Framework64\v4.0.xxxxx`):
    `msbuild /t:ycm_core /property:configuration=Release YouCompleteMe.sln`
10. Copy `ycm_core.pyd` from `ycm\Release` to `<USERFOLDER>\.vim\bundle\YouCompleteme\python` if it's not there already.


If you want semantic support for C-family languages, then you'll probably have to compile LLVM+Clang. See the main Installation Guide in YCM's README on the correct flags for cmake when you want clang support compiled in.

Note that Clang's support for Windows is still very experimental; if you try to
enable C-family semantic support in YCM using a libclang you compiled yourself
(or got somewhere else, doesn't matter), it's possible you'll have Vim locking
up and/or crashing on some C/C++/Objective-C files. If this happens, try to
compile your file with the raw `clang` binary, using the same flags that YCM is
giving libclang (you can see those by calling `:YcmDebugInfo` with your file as
the active buffer). If clang fails to compile the file, you've encountered a
clang issue, not a YCM one.

# Instructions for 32-bit

You will need [Visual Studio Express][vse] installed, or you can also install the [Windows SDK][winsdk], which are the command-line only tools.  These instructions are mostly minor modifications to the more detailed 64-bit instructions above, but for brevity here they are as follows:

1. Install the latest version of [Cream][cream].  This distribution contains 32-bit installers of Vim with the latest patches and is updated regularly.  YCM requires at least 7.3.584 installed.
2. You will need 32-bit versions of Python and CMake.  If you have [Chocolatey][chocolatey], you can `cinst python.x86` and `cinst cmake`, otherwise you will need to install these manually.
3. Install YCM with Pathogen/Vundle/etc.
4. Open a command prompt with the SDK utilities included in the PATH (e.g. msbuild.exe is in the %PATH%).
5. `cd path\to\ycm`
6. `cmake -G "Visual Studio 11" cpp`
7. `msbuild /t:ycm_core /property:configuration=Release YouCompleteMe.sln`
8. `copy ycm\Release\ycm_core.pyd python`

[vse]: http://www.microsoft.com/visualstudio/eng/downloads#d-express-windows-desktop
[vim-msvc]: https://code.google.com/p/vim/source/browse/src/INSTALLpc.txt
[python-dl]: http://www.python.org/getit/
[vundle-win]: https://github.com/gmarik/vundle/wiki/Vundle-for-Windows
[cmake]: http://www.cmake.org/cmake/resources/software.html
[x64vim]: https://bitbucket.org/Haroogan/64-bit-vim-builds-for-windows-64-bit/wiki/Home
[cream]: http://sourceforge.net/projects/cream/files/Vim/
[chocolatey]: http://chocolately.org
[winsdk]: http://msdn.microsoft.com/en-US/windows/desktop/hh852363.aspx