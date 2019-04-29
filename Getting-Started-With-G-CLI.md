# Basics

G CLI is a command line tool which communicates with a special library in your LabVIEW application or VI in order to add the ability to return standard output and exit codes which is very difficult or impossible otherwise.

## VI Setup

The VI you call should:

1. Have the G CLI library included to initiate the connection to the command line and communicate back to it. This is a very simple API with a connect, write and exit (with exit code) pattern.  
![CLI Example](https://forums.ni.com/legacyfs/online/197789_CLI.png)

2. Be set up to run on launch (if being run as a VI, not an executable).

As this suggests you can use this to call VIs in the LabVIEW environment OR once built into an executable.

## Launching a VI

Before launching a VI you should ensure LabVIEW will launch without any dialogs. The best thing is to open the VI manually and see if any dialogs come up. Examples are missing VIs or licensing dialogs. These will stop LabVIEW from running your code and must be corrected first.

To launch a VI in LabVIEW 2014 you then enter the command `g-cli --lv-ver 2014 "C:\nameofvi.vi"`. For the 64 bit version add the --x64 flag e.g. `labview-cli --lv-ver 2014 --x64 "C:\nameofvi.vi"`

To launch a VI which has been built into an executable you can just provide the exe path e.g. `g-cli "C:\nameofvi.exe"`. The program will detect the .exe extension and launch it directly (note: there was a bug in this in at least v1.4-v1.5. Update to v1.5.1 to use this mode).

If you want to provide your own command line parameters to your VI place them after a -- e.g. `g-cli --lv-ver 2014 "C:\nameofvi.vi" -- "parameter 1" "parameter 2"`. The quote marks tell Windows to ignore the spaces so it doesn't generate 4 parameters.

## Demo

There is an example VI that ships with the tool for you to try it out. To launch it call:

`g-cli --lv-ver <LABVIEW_VERSION> "<LABVIEW_DIR>\examples\Wiresmith Technology\G CLI\CLI Demo.vi" -- "demo 1" "demo 2"`

Then run the VI when it launches. This does not have auto-run set intentionally so you can see what happens if the code doesn't run (the interface times out) and can easily inspect the code.

# Full Command Line Interface

The command line contains a number of settings you can use for more advanced features:

`g-cli [options] launch-vi [-- application arguments]`

last argument (or last before -- if user arguments) is what to launch.

--version: Prints the program version and exits. Useful for checking the install is correct.

-v: Verbose mode. Very useful for debugging problems.

--no-launch: Doesn't launch anything automatically, you must run your software manually. Overrides --timeout to -1.

--lv-exe: **DEPRECATED IN 2.0** LabVIEW Executable to use. Only require if --lv-ver won't detect your LabVIEW install for some reason.

--lv-ver: LabVIEW version to use instead of specifying execution e.g. 2015

--x64: Launch in 64 bit LabVIEW

--timeout: Maximum time (in ms) to wait for the LabVIEW program to connect to the CLI (-1 = Infinity).

--kill: Forces the LabVIEW process to exit after the CLI receives a return code/error. Useful in CI systems to ensure LabVIEW has fully closed on completion.

Any arguments after -- are passed to the application.

# Continuous Integration

A major use case for this toolkit is in continuous integration systems. This toolkit is intentionally simple and does not include any specific steps to allow developers to create their own tools. If you are interested in this you can use the following tools from the web:

* LabVIEW CLI Common Steps. Github: https://github.com/LabVIEW-DCAF/buildsystem/.
* Command Line Tools for LabVIEW. Github: https://github.com/chinghwayu/Command-Line-Tools

It has been successfully used with Jenkins and Gitlab CI and should support any CI tool that can call to the Windows command line.

## What About The LabVIEW 2018 CLI Tool?

NI pre-announced that they will be shipping some tools for CI in LabVIEW 2018 (see https://labviewguru.com/2017/10/09/continuous-integration-ci-improvements-in-labview-2018/). We don't know much yet (as it hasn't been released) but it appears to use the CLI common steps library from above packaged with a similar tool for launching them.

For now we will continue to develop this tool as it is already a proven solution available today. We will keep an eye on what is released and understand if this tool adds any value or flexibility over what is included natively.