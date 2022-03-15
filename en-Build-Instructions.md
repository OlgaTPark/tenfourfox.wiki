For more instructions, see: <https://github.com/classilla/tenfourfox/wiki/HowToBuild45>
# Prerequisites
_I only have tried to build this version on Mac OS 10.8.5 with Xcode 4.6.3, so you might probably adapt these instructions for your system._
### You need python 2.7.3 or later (but not python 3 or later)
In Mac OS versions below 10.9 (Mavericks) the python version is too old.  You can update it from <https://www.python.org/downloads/mac-osx/>  
(Recommended: <https://www.python.org/downloads/release/python-2714/>)
### You need the SDK of Mac OS X 10.4 or 10.5 or 10.7 (in function of which Mac OS X version you are targetting)
You can extract it from an installer of Xcode 3, (still) available here: <http://developer.apple.com/downloads/>.  
You can also download it here: <https://github.com/phracker/MacOSX-SDKs/releases> (untested).  
With Xcode 4 and later, you can re-create a `/Developer` directory for your convenience:   
```
mkdir -p /Developer/SDKs
ln -s /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/*.sdk /Developer/SDKs/
```   
Install it in `/Developer/SDKs/` (create the directories if you use Xcode 4 or later)
### You need Autoconf 213
I used `brew install autoconf213` but `port install autoconf213` might work too.
### You need CCache
I used `brew install ccache`.
### You need yasm
Download it from `http://www.tortall.net/projects/yasm/releases/yasm-1.3.0.tar.gz` and decompresss the downloaded archive.  
To build it `cd` to the directory where you decompressed _yasm_ and do the following:  
```
mkdir build   
./configure --prefix="$(pwd)/build"   
./make install   
sudo cp ./build/bin/* /usr/local/bin/   
```
### You need a compatible C++11 compiler
Clang works great and I think Clang 3.1 or later should be compatible (and it's possible to build and run Apple version of Clang 3.1 up to 3.4 on Leopard).  
Building should also work with gcc 4.8.2 or later.  
If you want GCC, try `sudo port install gcc48` (untested).   
#### You need the C++11 standard library
Up to (and not including) TenFourFox FPR4, building works with pre-C++11 libraries such as the C++ library provided with GCC 4.0 (that's the default if you're building with the SDK of Mac OS X 10.4/10.5).  
Starting with TenFourFox FPR4, you NEED the C++11 STL (this is due to an update of the OpenType Sanitizer built-in library).  You can either use a compiler that will use by default the C++11 STL or use the TR1 headers of GCC 4.2.1 (provided with Mac OS X 10.6 and later or the corresponding SDK — notice that TR1 headers of GCC 4.0 won't work because <acronym title="Return Type Information">RTTI</acronym> is disabled in TenFourFox).  
If you choose the second option, you'll need to modify the file `/gfx/ots/src/moz.build`.  Go to line 59 (`CXXFLAGS += [`) and uncomment the lines `-nostdinc++` and either the couple of lines relative to SDK-based C++ STL or those relative to locallly installed C++ STL.    
The source code of OTS is already adapted to take in account this workaround.

### You need a custom version of `strip`
Classilla uses a version of `strip` based on the source code found in Xcode 3.2.6 (cctools 795) to Xcode 4.2 (cctools 809) and you can download it here: <http://master.dl.sourceforge.net/project/tenfourfox/tools/strip7-104fx-2.tar.gz>.   
I had no issue with the `strip` version provided with Xcode 4.6.3 on Mac OS 10.8.5.   
More info on the link on top of this page.
# Download Source (45 and up)
You can download the full source of the in-development repository at <https://github.com/OlgaTPark/tenfourfox/archive/Intel.zip>.   
And the specific versions here:  
 - FPR9: <https://github.com/OlgaTPark/tenfourfox/archive/FPR9-Intel.zip>   
 - FPR8: <https://github.com/OlgaTPark/tenfourfox/archive/FPR8-Intel.zip>   
 - FPR7: <https://github.com/OlgaTPark/tenfourfox/archive/FPR7-Intel.zip>   
 - FPR6: <https://github.com/OlgaTPark/tenfourfox/archive/FPR6-Intel.zip>   
 - FPR5: <https://github.com/OlgaTPark/tenfourfox/archive/FPR5-Intel.zip>   
 - FPR4: <https://github.com/OlgaTPark/tenfourfox/archive/FPR4-Intel.zip>   
 - FPR3: <https://github.com/OlgaTPark/tenfourfox/archive/FPR4-Intel.zip>   
 - FPR2: <https://github.com/OlgaTPark/tenfourfox/archive/FPR4-Intel.zip>   
 - FPR1: <https://github.com/OlgaTPark/tenfourfox/archive/FPR4-Intel.zip>   
 - ESR45.9: <https://github.com/OlgaTPark/tenfourfox/archive/45.9-Intel.zip>   

# Build
Edit the file `Intel.mozcfg` to match your configuration (explanations are inside this file) and rename it `.mozconfig`.  
If you have installed another version of python than the version shipped with your system, modify the PATH environement variable as follows:  
`export PATH=/usr/local/bin/:"$PATH"`   
After, use `./mach build` and hope it'll work!   
**NOTE:** Up to the FPR8 release, when compiling for Mac OS X 10.4, you maybe need to copy `obj-ff-dbg/dist/bin/libmozglue.dylib` to `obj-ff-dbg/dist/lib/` due to an unknown bug which is fixed by [`ef50c78`](https://github.com/OlgaTPark/tenfourfox/commit/ef50c78449501bde4f46ad1c00150bd593633d5b)!   
**NOTE:** Building in `Debug` doesn't work.   
# Distributing  
If you built an Univeral binary with several architectures, the final application package could be found inside `obj-ff-dbg/**any arch**/dist/universal`.  There's no modifications to do to this application package in order to distribute it.   
If you built a single-architecture application, you should get an `.app` package inside the `dist` subfolder of your `obj-ff-dbg`-folder.  This application is in fact a bunch of links pointing towards various files inside the `obj-ff-dbg` folder.  In order to have an application that could be redistributed, just copy it as follows:
```
cp -RL /path/to/built/TenFourFox.app /path/where/you/want/your/standalone/TenFourFox.app
```
And you're done!