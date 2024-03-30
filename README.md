# TOML syntax for SublimeText

TOML markup definition for TextMate and SublimeText. This builds on the syntax files commonly used and adds more granular parsing.

## Installation and Use

If you haven't already, [install Package Control](https://sublime.wbond.net/installation), then select `TOML` from the `Package Control: Install Package` dropdown list in the Command Palette.

To set this as your default TOML syntax, open a .toml file, then select `View -> Syntax -> Open all with current extension as... -> TOML`.


## Todo

The plan is have the same capabilities as `TOML-Lint`. For this propose, we need:

* Autocompletion based on schema validation.
* Enable validation against the specification
* Error highlighting

*All those are easy achievable using the `toml-parse` implementation, as Sublime Text uses Python under the hood for the plugins*.


## Contributing

Edit the yaml files with the `YAML-XXX` extensions, convert them to plist xml files, and send in a pull request. 
The easiest way to do this is by using [SublimeText Package Dev](https://github.com/SublimeText/PackageDev). You can do all of the above without leaving sublime text.

YAML is used since it's a lot more compact and easier to edit than xml.
