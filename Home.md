#Quick Start (Without Delegates)
* Clone the repo from https://github.com/juan-cardelino/imagemagick_lib_iphone to **dev_dir**/imagemagick_lib_iphone
* Checkout branch dev (this branch has the modifications to compile without delegate)
* cd **dev_dir**/imagemagick_lib_iphone
* mkdir -p ./build/IMDelegates
* Check iOS SDK version available (ls `xcode-select -print-path`/Platforms/iPhoneOS.platform/Developer/SDKs)
* Edit the env.sh script and add the correct SDK version
* Download ImageMagick (supose version 6.8.9-7) and decompress it to the **dev_dir**/imagemagick_lib_iphone/build folder
* cd **dev_dir**/imagemagick_lib_iphone
* edit the flags.sh to add or modify required compilation options
* run ./all.sh 6.8.9-7

# Compilation script testing
Here I will document the attempts to compile Magick++ for iOS.
I tried to use the script  to compile imagemagick for iOS in the following scenario:
* ImageMagick 6.8.9-7 
* clang Apple LLVM version 5.1 (clang-503.0.40) (based on LLVM 3.4svn)
Target: x86_64-apple-darwin13.3.0
Thread model: posix
* delegates (from magick’s ftp):
   * libpng: 1.6.13
   * libtiff: 4.0.3
   * libjpeg: 9a

I’ve made it in two steps, first compiled magick (C version) as provided by Claudio, and after that modified the scripts to enable Magick++ compilation

## Magick Compilation
I had partial success, I found several issues that I list below. I was able to fix most of them, but one remains bothering me.
  1. I had to edit env.sh to change libpng version, because the script asked for 1.6.10, and current version is 1.6.13.
  1. It complained when compiling magick (after delegates) that it couldn’t find fontconfig, and as I don’t need it on mobile, I edited im_compile.sh to add the -—without-fontconfig (line 41). That went well, and it stopped complaining.
  1. Same happened with libcms2, I tried to add --without-lcms --without-lcms2 to the same line of im_compile.sh but it kept asking for it. After that I’ve found out that your scripts have some sort of ‘memory’. I deleted the whole build directory and then worked again.
  1. When trying the generated libraries in xcode, lib tiff complained about undefined references to lzma. I tried the following:
     1. modify both compile_im.sh and compile_tiff.sh and add the option —disable-lzma. This didn’t work. Generated lib tiff kept asking for lama
     2. Searched in the available frameworks within XCode and added liblzma (in build phases). This worked.

## Magick++ Compilation
In order to compile magick++ I had to make several changes.
  1. Enable —with-magick-plus-plus
  2. Define CXX variable with proper compiler and CXXFLAGS with the arch flags, and add them to both intel and arm compilations
  3. Add a new block of code joining all versions of libMagick++
  4. When testing the sample project I got undefined references to STL members, so I had to add some libraries (in build phases): libc++

## Tips:
removing dependencies: Pango, X11, fftw
adding or removing libstdc++ on compiler flags

## Caveats
1. Seems that in this context the constructor Image(std::string) is not defined. I don't know if this is a mistake or the intended behaviour.

## Tested platforms
* OSX Yosemite 10.10.5
  * ImageMagick 6.8.9-7
  * Apple LLVM version 7.0.0 (clang-700.0.72)
Target: x86_64-apple-darwin14.5.0 
Thread model: posix
  * delegates (from magick’s ftp):
     * libpng: 1.6.13
     * libtiff: 4.0.3
     * libjpeg: 9a
 * OSX El Capitan 10.11.5
   * ImageMagick 6.8.9-10
   * Apple LLVM version 7.3.0 (clang-703.0.31) Target: x86_64-apple-darwin15.5.0

## Changelog
 * 2014.09: first working version
 * 2015.10: Medium changes to comply with XCode 7.0
   * ./configure test was wrong, and tested building OSX executables instead of simulator ones, thus I had to add -mmin-iphone-version
   * LDFLAGS and CFLAGS needed to be modified for INTEL targets adding SIMSDKROOT location 
 * 2016.07.01: Tested in OSX El Capitan and Magick 6.8.9-10