# Playing H264 content with FFmpeg
It's possible to play H264 videos (mp4 and maybe QuickTime) with FFmpeg.  The following instructions will guide you in this process.   

## Prerequisites
_Only tested on Mac OS X 10.5.8 Intel. — I never succeeded to run it on Mac OS X 10.4.9 Intel Server._   
You need a version of TenFourFox (or Firefox) that was build with FFmpeg support (by adding `ac_add_options --enable-ffmpeg` to `.mozconfig`).  It's the case of TenFourFox versions released [here](https://github.com/OlgaTPark/tenfourfox/releases/)
### Backgroud
Because mozilla never liked the license of H264 (and this license is incompatible with the _Mozilla Public License_), they never shipped a H264 decoder into Firefox.  
Fortunately, Mozilla offers a lot of ways to use a H264 codec made available by third-parties.  FFmpeg is one of these.   
   
Due to the behaviour of mozilla with the H264 codec, I don't know if I can ship FFmpeg into TenFourFox, that's why I offer it as a separate component.   

There's also other solutions, such as:   
 - On Mac OS X 10.6 (Snow Leopard) and later, Firefox and TenSixFox both support playing H264 content with the help of a codec furnished by Cisco and which is automatically installed by Firefox/TenSixFox;   
 - On Mac OS X 10.7 (Lion) and later, Firefox and TenSixFox both support playing H264 content with the help of codecs shipped in Mac OS X by Apple;
## Using FFmpeg with _FFmpeg Enabler_
In order to allow you to play H264 content into TenFourFox, I give you an utility named _FFmpeg Enabler_ that could be freely downloaded here: <https://github.com/OlgaTPark/tenfourfox/files/2897856/FFmpeg.Enabler.app.zip>    
This utility runs on Mac OS X 10.4 (Tiger) and later, on (32-bits) PowerPC and 32/64-bits Intel Platforms.   

On startup, _FFmpeg Enabler_ will ask you to choose the TenFourFox application on which you want to operate.  Then four options are available:
 - Launch profile manager: launches the _Profile Manager_ of TenFourFox in order to allow you to manage your profiles.  This option does not modify the TenFourFox application you selected on startup;
 - Launch with FFmpeg support: launches TenFourFox with H264 support, but only for the session that you launched.  This option does not modify the TenFourFox application you selected on startup;
 - Install FFmpeg: installs FFmpeg inside the TenFourFox application you selected on startup.  You'll be able to play H264 content without running (or requiring the presence of) FFmpeg Enabler;
 - Use this version for TenFourFoxBox: makes an alias named TenFourFoxBoxRunner inside your `Applications` folder in order to allow TenFourFoxBox to use the version of TenFourFox you selected on startup (see: [FoxBoxes Instructions](https://github.com/OlgaTPark/tenfourfox/wiki/en-FoxBoxes-Instructions));
## How to build FFmpeg
The following instructions will tell you how to build FFmpeg 2.8.15 as an Universal binary (`i386`, `x86_64` and `ppc`).   
You need first Yasm.  Download and decompress it from <http://www.tortall.net/projects/yasm/releases/yasm-1.3.0.tar.gz> and `cd`to the decompressed directory.  Configure and build yasm with:
```csh
./configure --prefix="$(pwd)/opt"
make
make install
export PATH="$PATH":"$(pwd)/opt/bin"
```
Make sure that your `PATH` environment variable points to the `yasm` executable.   
Then you can download and decompress FFmpeg from <https://github.com/FFmpeg/FFmpeg/archive/n2.8.15.tar.gz> and `cd` to the decompressed directory.  The general `configure` and `make` commands are:
```csh
/configure --disable-protocols --disable-programs --disable-doc \
           --disable-static --enable-shared --disable-debug --disable-sdl \
           --disable-libxcb --disable-securetransport --disable-swresample \
           --disable-swscale --disable-avdevice --disable-avfilter \
           --disable-d3d11va --disable-dxva2 --disable-vaapi --disable-vda \
           --disable-vdpau --enable-asm --enable-yasm --enable-avcodec \
           --extra-ldflags=-mmacosx_version_min=10.4 \
           --optflags=-O4
make && make install
```
along with that, you need some more specific flags to add to the `configure` script for each wanted architecture.  Those are:   
   
|Architecture|Flags                                                                                                                               |
|:----------:|:-----------------------------------------------------------------------------------------------------------------------------------|
|    i386    | `--prefix="$(pwd)/opt-i386" --cc='gcc-4.2 -arch i386' --cxx='g++-4.2 -arch i386' --arch='i386'`                                     |
|   x86_64   | `--prefix="$(pwd)/opt-x86_64" --cc='gcc-4.2 -arch x86_64' --cxx='g++-4.2 -arch x86_64' --disable-yasm --arch='x86_64' --cpu='x86_64'`|
|    ppc     | `--prefix="$(pwd)/opt-ppc" --cc='gcc-4.2 -arch ppc' --cxx='g++-4.2 -arch ppc' --disable-yasm --arch='ppc' --cpu='ppc'`              |

Please notice that:
- We need GCC 4.2 or later;   
- We need to specify the target architecture to GCC, the `--arch` `configure` flag isn't enough and `--cpu` doesn't work with yasm;    
- We place each built architecture in a separate directory;   
- You have to repeat the "general" configure and make commands with the specific flags of the previous table for each wanted architecture;   

If you're still alive on this step you could fix the install names of the generated libraries and make an Universal one.  For each `opt-arch` directory do:
```csh
cd opt-arch
for i in $(ls -1 -w -F | sed -n -E 's/(.+\.[0-9]+\.dylib)@$/\1/p')
do
	install_name_tool -id "@loader_path/$i" "$i"
	for j in $(ls -1 -w -F | sed -n -E 's/(.+\.[0-9]+\.dylib)@$/\1/p')
	do
		install_name_tool -change "$(pwd)/$j" "@loader_path/$j" "$i"
	done
done
cd ..
```
Then generate the Universal binary:
```csh
cd "opt-i386/lib" # or any other opt-arch directory
LIBAVCODEC_VERSION=$(ls -1 -w -F | sed -n -E 's/libavcodec(.+)\*$/\1/p' | cut -d '.' -f 2)
LIBAVFORMAT_VERSION=$(ls -1 -w -F | sed -n -E 's/libavformat(.+)\*$/\1/p' | cut -d '.' -f 2)
LIBAVUTIL_VERSION=$(ls -1 -w -F | sed -n -E 's/libavutil(.+)\*$/\1/p' | cut -d '.' -f 2)

cd ../..
mkdir -p opt/lib

lipo -output "opt/lib/libavcodec.$LIBAVCODEC_VERSION.dylib" -create "opt-i386/lib/libavcodec.dylib" \
	"opt-x86_64/lib/libavcodec.dylib" \
	"opt-ppc/lib/libavcodec.dylib"
lipo -output "opt/lib/libavformat.$LIBAVFORMAT_VERSION.dylib" -create "opt-i386/lib/libavformat.dylib" \
	"opt-x86_64/lib/libavformat.dylib" \
	"opt-ppc/lib/libavformat.dylib"
lipo -output "opt/lib/libavutil.$LIBAVUTIL_VERSION.dylib" -create "opt-i386/lib/libavutil.dylib" \
	"opt-x86_64/lib/libavutil.dylib" \
	"opt-ppc/lib/libavutil.dylib"

echo 'Just Like That!'
```
The resulting binaries are in the opt/lib folder and can be put in `TenFourFox.app/Contents/MacOS`.   
A last note: FFmpeg stores the build path and `configure` options in the generated libraries.  Make sure your files are in a path that doesn't leak sensitive information ;-).

## Which modifications were made to TenFourFox in order to run FFmpeg?
Code change are located [here](https://github.com/OlgaTPark/tenfourfox/commit/a22d83f6b190a71386fe193ee1f3f08dc1639d39).   
Basically Firefox uses NSPR to load FFmpeg libraries (in fact it only loads `libavcodec.dylib`).  Under 32-bit Mac OS X, NSPR uses `NSAddressOfSymbol` in order to get the adresses of the needed symbols inside FFmpeg.  Unfornately some of the required symbols are located into other libraries loaded by `libavcodec` and `NSAddressOfSymbol` doesn't extends its search to those libraries.  Fortunately, we don't have this problem with `dlsym` and code changes take in account behaviour.    
As a extra, code changes also look for FFmpeg libraries inside the `MacOS` folder of the application package in order be able to bundle them into Firefox/TenFourFox (and that's what `FFmpeg Enabler` does).

## Troubbleshooting
###### FFmpeg is not enabled
Enable it into `about:config`.  Set the `media.ffmpeg.enabled` setting to `true`by double-clicking it.    
###### How to check if I can play H264 movies?
You can freely check for H264 support on the following webpage: <http://www.quirksmode.org/html5/tests/video.html>   
###### How to see TenFourFox/Firefox logs about FFmpeg with NSPR logging?
```csh
export MOZ_DEBUG=1
export NSPR_LOG_MODULES=PlatformDecoderModule:5				# Enables NSPR logging for FFmpeg
export DYLD_PRINT_LIBRARIES=1						# Enables logging of loaded libraries by `dyld`
export DYLD_LIBRARY_PATH='FFmpeg Enabler.app/Contents/Resources/FFMPEG'	# Specify the path to FFmpeg libraries
/Applications/TenFourFox.app/Contents/MacOS/firefox			# Runs TenFourFox
```
