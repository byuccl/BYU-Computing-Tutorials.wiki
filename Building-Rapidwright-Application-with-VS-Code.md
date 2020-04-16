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

4. Download the data and jar files:

4. Build Rapidwright: `gradle build`