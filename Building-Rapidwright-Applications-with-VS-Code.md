This page describes how to download and compile Rapidwright, and use it in your own applications.  It explains how to use Gradle to build Rapidwright, and your own project, and how to edit, compile, and run your code using VSCode.


# Download and Compile Rapidwright

1. Clone rapidwright to your machine:    
```
mkdir ~/rapidwright
git clone https://github.com/Xilinx/RapidWright ~/rapidwright
```
2. Update to the version you want to use:
```
cd ~/rapidwright
git checkout v2018.3.2-beta
```
3. If you are using a version of Rapidwright 2018 or earlier, you need to fix the code directory structure in order for it to compile with Gradle:
    - `mkdir src`
    - `mv com src`
    - Then edit the `build.gradle` file, and update the line `srcDirs = ['com']` to `srcDirs = ['src']`

4. Navigate to the [appropriate release of RapidWright](https://github.com/Xilinx/RapidWright/releases) for the version you are using and download the ''rapidwright_data.zip'' and ''rapidwright_jars.zip'' file.  Extract these files and place them such that you have this file structure:
  - `~/rapidwright/data/*`
  - `~/rapidwright/jars/*`
5. Build Rapidwright: `gradle build`
  - RapidWright will be compiled into `build/libs/rapidwright.jar`


# Creating your own RapidWright Application

1. Set the environment variable `RAPIDWRIGHT_PATH` to be the installation path of rapidwright.

export RAPIDWRIGHT_PATH=/mnt/c/Users/Jeff/shorts/rapidwright