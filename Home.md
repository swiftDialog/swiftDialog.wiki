# Getting Started with Dialog

Dialog's purpose is intended as a helper utility for macadmins to use via script to display a dialog to present information to a user and report the action the user took which can be later used for more script processing or simply used to display some piece of information.

Dialog accepts input from the command line with one or more [command line options](https://github.com/bartreardon/Dialog-public/wiki/Command-Line-Options) to tell Dialog what to display and how to display it.

There are a number of options available that can be used to customise what you want to show that can range from the very simplistic informational display to more complex processing with text entry, dropdown list, image display and more.

## Running Dialog

The **.pkg** installer from the [releases](https://github.com/bartreardon/Dialog-public/releases) page will install Dialog to `/usr/local/bin/dialog` which should also be in the default `$PATH` on macOS

To call dialog from your script, you can use the full path or rely on `$PATH`

`$ dialog --title ...`

or

`$ /usr/local/bin/dialog --title ...`

At the most basic level, dialog can simply use the `--title` and `--message` command line options to present a dialog with the desired message.

Dialog can perform much more than that though and you should  read the [Command Line Options](https://github.com/bartreardon/Dialog-public/wiki/Command-Line-Options) page for a full list of options available or call dialog with the `--help` option.

## Requirements:

### macOS
Dialog is a universal binary app written using SwiftUI as such **it only supports macOS 11 and newer** at this point in time. There are curently no plans to port to earlier releases of macOS (onward and upward as they say).

### Read more about:

[Customising Dialog's Title](https://github.com/bartreardon/Dialog-public/wiki/Customising-the-Title)

[Customising Dialog's Message Display](https://github.com/bartreardon/Dialog-public/wiki/Customising-the-Message-area)

[Customising the image displayed in Dialog's Icon area](https://github.com/bartreardon/Dialog-public/wiki/Customising-the-Icon)

[Adding a Banner Image](https://github.com/bartreardon/Dialog-public/wiki/Displaying-Banner-Images)

[Customising the Buttons and Button Behaviour](https://github.com/bartreardon/Dialog-public/wiki/Buttons-and-button-behaviour)


# Support

Dialog was started in part as a learning exercise in how to write applications using SwiftUI and partly to satisfy a need for a way to communicate information to mac users in a style that I liked.

Support can be offered by [creating an issue](https://github.com/bartreardon/Dialog-public/issues). Feature requests are also welcome.

## Features that will probably not be added or have no plans to add

* Notifications - You should look to either [Yo](https://github.com/sheagcraig/yo) or [Notifier](https://github.com/dataJAR/Notifier), both excellent notification apps. (ok, I changed my mind on this one - Notifications will be a part of swiftDialog v2.0 coming soon)

# Contact

You can reach the author over at the [Macadmins slack](https://www.macadmins.org/slack) in the #swiftdialog channel (username @bartreardon - usually hanging out in #anzmac) however please limit any support queries or general questions to github, at the very least so your problem can be tracked and addressed. Thank you 😃
