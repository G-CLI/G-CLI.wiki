The LabVIEW interface library allows you to communicate with the command-line interface that launched the VI.

# API
## Start CLI Interface
![](https://github.com/JamesMc86/G-CLI/blob/master/docs/start%20cli%20interface.png)

This establishes the connection back to the command line and provides you with the working directory of the command line and any parameters provided to the VI.

## Write String
![](https://github.com/JamesMc86/G-CLI/blob/master/docs/cli%20interface%20write%20string.png)

Writes the text back to the stdout of the command line. Note: you have to include your own new line characters.

## Path From Parameter
![](https://github.com/JamesMc86/G-CLI/blob/master/docs/path%20from%20parameter.png)

Takes the working directory and a parameter which represents a file and converts it to an absolute path for access.

## Exit With Code
![](https://github.com/JamesMc86/G-CLI/blob/master/docs/exit%20with%20code.png)

Close the connection to the command line and force the command line application to exit with the code provided. 

## Exit with Error Cluster Code
![](https://github.com/JamesMc86/G-CLI/blob/master/docs/exit%20with%20error%20cluster.png)

Like Exit With Code but instead, this will inspect the error cluster and if there is an error, output a text description and exit the command line with the error code.