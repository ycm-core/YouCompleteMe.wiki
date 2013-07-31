Please note that there is **no official YCM support for Windows**, so don't complain if these instructions don't work for you. You are encouraged to improve this Wiki page and send pull requests that improve Windows support, but **DON'T** create issues on the tracker asking for Windows-related code changes or docs.

Before starting this installation procedure, it's _critically_ important that you understand that the architecture (`x86` vs `x86-64`) that you build `ycm_core.pyd` for has to match the architecture of the `python27.dll` on your system _and_ the architecture of the Vim binary you will be running. All three need to match, otherwise things won't work.

# Known issues

YCM seems not integrates with UltiSnips on Windows. You can either change key bindings or send pull requests to solve this problem.

# Instructions for 64-bit using Visual Studio 2012 Express

Here's a sequence of steps that worked on Windows 7 x64. These instructions build YCM **without** semantic support for C-family languages.

1. Install [Visual Studio 2012 Express for Windows Desktop][vse].
2. [Download Python 2.7 x86-64 for Windows][python-dl].
3. **IMPORTANT:** You need to have a 64-bit build of Vim for YCM to work. [Haroogan][x64vim] has 64-bit builds for patch level 7.3.761 that are confirmed working.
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
10. Copy `ycm_core.pyd` from `ycm\Release` to `<USERFOLDER>\.vim\bundle\YouCompleteMe\python` if it's not there already.


If you want semantic support for C-family languages, look for instructions below.

Note that Clang's support for Windows is still very experimental; if you try to
enable C-family semantic support in YCM using a libclang you compiled yourself
(or got somewhere else, doesn't matter), it's possible you'll have Vim locking
up and/or crashing on some C/C++/Objective-C files. If this happens, try to
compile your file with the raw `clang` binary, using the same flags that YCM is
giving libclang (you can see those by calling `:YcmDebugInfo` with your file as
the active buffer). If clang fails to compile the file, you've encountered a
clang issue, not a YCM one.

# Instructions for 64-bit using MinGW64

Here's a sequence of steps that worked on Windows 8 x64. These instructions build YCM **without** semantic support for C-family languages.

1. Download the -win64 version of [MinGW64][mingw64]. Extract the archive to `C:\MinGW64` and add `C:\MinGW64\bin` to your PATH
2. Install [Python 2.7 x86-64 for Windows][python-dl].
3. **IMPORTANT:** You need to have a 64-bit build of Vim for YCM to work. [Haroogan][x64vim] has 64-bit builds for patch level 7.3.761 that are confirmed working.
4. Install [CMake][cmake].
5. Install [Vundle][vundle-win].
6. Install YouCompleteMe using Vundle.
8. Edit `%USERPROFILE%\.vim\bundle\YouCompleteMe\cpp\CMakeLists.txt` and add the following lines:  
    `set(CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE} -include cmath")`  
    `add_definitions(-DBOOST_PYTHON_SOURCE)`  
    `add_definitions(-DBOOST_THREAD_BUILD_DLL)`  
    `add_definitions(-DMS_WIN64)`  
9. Edit `%USERPROFILE%\.vim\bundle\YouCompleteMe\cpp\ycm\ycm_core.cpp` and comment out the last three lines so they look like this:  
    `// namespace boost {`  
    `// void tss_cleanup_implemented() {}`  
    `// };`
7. Create a `build` directory and `cd` into it.
10. Run `cmake -G "MinGW Makefiles" . %USERPROFILE%\.vim\bundle\YouCompleteMe\cpp`
11. Run `mingw32-make ycm_core` (Don't worry about the `32` in that command)
12. Copy `ycm_core.pyd` from `ycm\` to `%USERPROFILE%\.vim\bundle\YouCompleteMe\python`

# Instructions for Cygwin (non-clang)
Make sure to use the Cygwin packages of python, gcc4, and cmake--not the downloadable windows binaries of CMake and Python.

0. Compile VIM (might not be necessary if the cygwin Vim version is greater than 7.3.538): https://gist.github.com/saamalik/5808448
1. Install the following packages through Cygwin setup.exe: *python*, *gcc4*, and *CMake*. Versions I used: `python-2.7.3-1`, `gcc-4.5.3-3`, and `cmake-2.8.9-2`, 
2. `cd ~/.vim/bundle/YouCompleteMe`
3. `mkdir build_cygwin && cd build_cygwin`
4. `cmake -G "Unix Makefiles" . ../cpp` # ignore the legacy cygwin error bla bla bla
5. `make ycm_core`
6. `cd ~/.vim/bundle/YouCompleteMe/python/`
7. `cp ~/.vim/bundle/YouCompleteMe/build_cygwin/ycm/ycm_core.pyd ycm_core.dll` # notice the extension rename--cygwin python imports dll, pyc, and py extensions (NOT pyd)

I've uploaded my compiled version to (2013-07-27): https://github.com/saamalik/dotvim/tree/master/windows/windows_binaries

# Instructions for Cygwin (clang)
Note: This is very naive manual, somebody should be able to do it better. I am writing it from my memory.

Make sure to use the Cygwin packages of python, gcc4, and cmake--not the downloadable windows binaries of CMake and Python. Be sure that you are NOT using cygwin clang packages. You cannot use cygwin clang, because there is an old version of it. (you need at least version 3.2). Following note has been taken with clang 3.4.  
1. Download and compile LLVM and clang and follow their manual http://clang.llvm.org/get_started.html  
2. I was not able to finish `make` with LLVM/CLANG under the cygwin (with cmake generated Makefiles), but if you are, you should have clang installed in /usr/local/ directory.  
If `make` fails for you too in the test phase (after message "Linking CXX executable ../../../../bin/c-index-test.exe" message), follow 3 else follow 6.  
3. Copy llvm/include into the /usr/local/include  
4. Copy llvm/tools/clang/ /usr/local/include  
5. Copy directories {bin, include, lib, share} from your clang build directory into the /usr/local  
6. Compile YCM:  
   `cd ~/.vim/bundle/YouCompleteMe`  
   `mkdir build_cygwin && cd build_cygwin`  
   `cmake -G "Unix Makefiles" -DPATH_TO_LLVM_ROOT=/usr/local -DTEMP=/usr/local/bin/cygclang.dll . ../cpp`  
   `make ycm_core`  
7. `cp ~/.vim/bundle/YouCompleteMe/build_cygwin/ycm/ycm_core.pyd ycm_core.dll` # notice the extension rename--cygwin python imports dll, pyc, and py extensions (NOT pyd)
   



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

# Instructions for compiling YCM with Clang support

 Building YCM with Clang support on Windows is more complicated and time-cosuming because of need to build Clang. These instructions are proved to work with a 32-bit version of Vim.

1. Install all requirements from the instructions above. Dont compile anything yet.
2. Install and build LLVM and Clang. You can find detailed instructions [here][clang]. **Note:** you will need to build a `clang` project and all projects in `clang libraries` section.
3. Create a build directory and `cd` into it.
4. Suppose you are've successfully build Clang in a `C:\build` dir. Now, run `cmake -G "Visual Studio 11" -DPATH_TO_LLVM_ROOT=C:\build . <USERFOLDER>/.vim/bundle/YouCompleteme/cpp`. Dont forget to change a VS version and a path to Clang build dir if you are using different VS version or build path.
5. Open the SLN file in VS2012, change to Release mode `(Build -> Config Manager -> Active Solution Config -> Release in VS2012)`. Open `ycm_core` Project Properties window. Add following paths:
    * Add `C:\build\lib\Release\libclang.lib` to `Configuration Properties -> Linker -> Input -> Additional Dependencies` field. Dont forget to change `C:\build` if you are using another Clang build dir.
    * Add `<USERFOLDER>\YouCompleteMe\cpp\llvm\include` to `Configuration Properties -> C/C++ -> Additional Incude Directories` field.
6. Now build `ycm_core` solution. If you are getting errors like:
    * `'boost::bind' : ambiguous call to overloaded function`. This issue was fixed, try updating to the latest version of YCM.
    * `unresolved external symbol __imp__clang_createIndex` - that means that linker cant find Clang libraries. Check your path specified in `Configuration Properties -> Linker -> Input -> Additional Dependencies` field.
7. If building successfully finished, copy `ycm_core.pyd` from `ycm\Release` **and** `libclang.dll` from `C:\build\bin\Release` to ``<USERFOLDER>\.vim\bundle\YouCompleteme\python``.

**Note** that entire Clang support for Windows is still not finished. Actually, if you will try to compile a file with a `clang.exe` from `C:\build\bin\Release` folder you probably will see an error. That's because Clang tries to find a Microsoft `link.exe` and on most systems its not in PATH. You can fix this error by using GNU `ld` by passing `-target i686-pc-mingw32` option to `clang`. Also Clang currently cant properly parse MSVC headers which results in errors like `intrin.h:774:27: error: expected unqualified-id __MACHINEX86X_X64(__m128i _mm_shufflehi_epi16(__m128i,int))`. Currently there is not much that you can do about this errors.

Fortunately, this problems doesn't affect auto-complete functions of Clang, they are working fine, but performance is actually pretty poor. The issues, however, affect clang syntax checking. Most probably you will not get a correct syntax checking for a large projects like YCM due to inability to parse MSVC headers and will get things like `too many errors emitted, stopping now`.

So, think twice if you are willing to use Clang completer on Windows. It does work, but it's far from stable and all problems are on Clang side, not YCM.

[vse]: http://www.microsoft.com/visualstudio/eng/downloads#d-express-windows-desktop
[vim-msvc]: https://code.google.com/p/vim/source/browse/src/INSTALLpc.txt
[python-dl]: http://www.python.org/getit/
[vundle-win]: https://github.com/gmarik/vundle/wiki/Vundle-for-Windows
[cmake]: http://www.cmake.org/cmake/resources/software.html
[x64vim]: https://bitbucket.org/Haroogan/64-bit-vim-builds-for-windows-64-bit/downloads
[cream]: http://sourceforge.net/projects/cream/files/Vim/
[chocolatey]: http://chocolatey.org
[winsdk]: http://msdn.microsoft.com/en-US/windows/desktop/hh852363.aspx
[clang]: http://clang.llvm.org/get_started.html
[mingw64]: http://iweb.dl.sourceforge.net/project/mingw-w64/Toolchains%20targetting%20Win64/Personal%20Builds/rubenvb/gcc-4.8-release/