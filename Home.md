***NOTICE: this used to be called FPGA-Tutorials but was recently renamed.  For now it is forwarding from the old address but that likely will change in the future.  Please bookmark the new address.***


## Tutorials on Basic Tools/Techniques
  * [Create a Linux VM](CreateLinuxVM)
  * [Networking in a Linux VM](NetworkingLinuxVM)
  * [Tcl for Vivado](TclVivado)
  * [Python Virtual Environments](PythonVirtualEnvironments)
  * [SSH Keys](SShKeys)
  * [SystemVerilog Testbenches - An Alternative to Tcl](SVTestbenches)
  * [Races in Testbenches](RacesInTestbenches)
  * [Tutorial on 'make'](MakeTutorial)
  * [Vivado 2017.2 on Ubuntu 20.04 LTS](Vivado2017.2onUbuntu20.04LTS)

## Lab/Computer Setup
  * [[What Operating System should I use?|os]]
  * [[How do I connect to my machine in the lab remotely?|remote access]]
  * [[Installing Vivado/Vitis|Installing Vitis and Vivado]]

## Running Software on the ARM Processor
### Bare Metal
  * [[https://github.com/byuccl/FPGA-Tutorials/blob/master/vivado-sdk-hls/vivado_tutorial.pdf]]  This tutorial describes setting up a basic ARM processor project in Vivado, and then importing it into the Xilinx SDK in order to run a "Hello World" application.  The tutorial also describes adding an HLS IP to your Vivado project, and interacting with it from the SDK software.

### Running Linux
  * [[Setting up and connecting to a PYNQ-based board|pynq_board_setup]]

## Rapidwright
  * [[Compiling and Running Rapidwright in VSCode|Building-Rapidwright-Applications-with-VS-Code]]

## Linux on FPGAs 

### Creating custom Linux drivers
  * See resources here: [[http://linux427.groups.et.byu.net/wiki/doku.php?id=start]]. Specifically:
    * [[Lab 4 about creating your first device driver|http://linux427.groups.et.byu.net/wiki/doku.php?id=lab_4]]
    * [[Linux Device Drivers|http://linux427.groups.et.byu.net/wiki/doku.php?id=linux_drivers]]
    * [[Linux Platform Devices and the Device Tree|http://linux427.groups.et.byu.net/wiki/doku.php?id=linux_dt]]

### Creating custom Linux Images
  * [[Creating a custom Linux image for the Ultra96 board|https://github.com/byuccl/FPGA-Tutorials/blob/master/create_linux_image_for_ultra96/ULTRA96_Custom_Linux_Image.pdf]]
  * [[Creating a custom Linux image for the UltraZed board|https://github.com/byuccl/FPGA-Tutorials/blob/master/create_linux_image_for_ultrazed/ultrazed_petalinux_tutorial.pdf]]

