Vivado can be 100% controlled using Tcl from a command prompt.  This makes it possible to create scripts to do everything you may want to do.  This tutorial will help you get started.

### Command Line vs. Gui Mode

You can start Vivado multiple ways from an O/S command line:

    vivado  # Start normally with GUI
    
    vivado -mode tcl   # Start in command line mode
    
    # Specify where to put .log and .jou files to not put them in the current directory
    vivado -log /tmp/vivado.log -journal /tmp/vivado.jou

Later, you can turn the GUI on and off from the Tcl command line as you like:

    start_gui
    
    stop_gui

Thus, you can work in whatever mode is mode comfortable.  DON'T FORGET - you can run all the Tcl commands you want even when in GUI mode from the Tcl Command Line.  But, commands will operate more slowly in GUI mode - if you have lots of processing to do, turn off the GUI while you do it and it will go faster.


