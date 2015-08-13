****Welcome to the LabVIEW-CLI wiki!

# Dev Docs

## LabVIEW-CLI -> LabVIEW Command Line Parameters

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
