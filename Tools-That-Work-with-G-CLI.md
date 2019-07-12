This page is intended to be a directory of the tools that have been created to work with G CLI, primarily for continuous integration.

# Shipping with G CLI

## Echo

Echos back any parameters you enter. Useful for testing the setup and install for a given LabVIEW version.

Example:
`g-cli --lv-ver 2011 echo -- one two three`

## Quit LabVIEW

Quits LabVIEW that is open. Maybe useful to control in a script when LabVIEW is closed.

Optional parameter -delay which specifies a time delay in ms. Default is 1000ms.

Example:
`g-cli --lv-ver 2011 quitLabVIEW -- -delay 500 `

# Legacy

The follow repos absolutely work, but they don't take advantage of the search integration within G CLI.

* LabVIEW CLI Common Steps. Github: https://github.com/LabVIEW-DCAF/buildsystem/.
* Command Line Tools for LabVIEW. Github: https://github.com/chinghwayu/Command-Line-Tools