#Welcome to the G-CLI wiki!

## Launching

When installed with the supplied installer the application is added to Windows path variable so you can launch it from any command line using `g-cli`

## Usage

See the [Getting Started Guide](https://github.com/JamesMc86/G-CLI/wiki/Getting-Started-With-G-CLI) for up to date command line argument options.

## Dev Docs

### LabVIEW-CLI -> LabVIEW Command Line Parameters

`-p:[port number]` - Which TCP port to connect back to the command line agent on.

Followed by any additional custom parameters.

## Message Format

Messages during operation only really go from LabVIEW to LabVIEW CLI they are flattened binary and include:

32 bit message length.
4 char message type.
n char message contents.

Available message types will be:

* EXIT - Exit the process. The message contents are a string of the decimal number. (up to v1.5.2 this was an I32 encoding of the number)
* OUTP - Write to the console. The message contents are a string to be written to the console.

The maximum length of data payload is 8992 bytes (9000 - overheads). Longer messages should be split across multiple messages.

However, we do send a couple of initial messages to the LabVIEW code on startup.

* ARGS - With a payload of tab delimited arguments.
* CCWD - Working directory as a string.

These messages must be received before LabVIEW starts.

## Integration Tests

A batch file has been created which calls some VIs to allow for some integration testing. The file is \Integration Tests\Run Integration Tests.bat and it can be called either without arguments to use the installed version or you can add a folder to find the labview-cli.exe.

For example, in CI if we want to call it against the latest build we call "Run Integration Tests.bat" "..\C Sharp Source\LabVIEW CLI\bin\release\"
