#Welcome to the LabVIEW-CLI wiki!

## Launching

When installed with the supplied installer the application is added to Windows path variable so you can launch it from any command line using `labview-cli`

## Command Line Arguments

last argument (or last before -- if user arguments) is what to launch.

-v: Verbose mode.

--no-launch: Doesn't launch anything automatically, you must run your software manually.

--lv-exe: LabVIEW Executable to use. Defaults to LV 2014 32 bit default path at the minute.

Any arguments after -- are passed to the application.

## Dev Docs

### LabVIEW-CLI -> LabVIEW Command Line Parameters

`-p:[port number]` - Which TCP port to connect back to the command line agent on.

Followed by any additional custom parameters.

## Message Format

Messages only really go from LabVIEW to LabVIEW CLI they are flattened binary and include:

32 bit message length.
4 char message type.
n char message contents.

Available message types will be:

* EXIT - Exit the process. The message contents is an I32 exit code.
* OUTP - Write to the console. The message contents are a string to be written to the console.

The maximum length of data payload is 8992 bytes (9000 - overheads). Longer messages should be split across multiple messages.
