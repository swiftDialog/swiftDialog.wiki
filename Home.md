# Getting Started with Dialog

Dialog is fairly simple in its purpose and behaviour.

Its job is to be called from a script to display a dialog to present information to a user and report the action the user took which can be later used for more script processing or simply used to display some piece of information.

There are a number of options available that can be used to customise what you want to show.

## Running Dilog
Dialog is currently offered in two variants. A `Dialog.app` bundle and a cli `dialog`. In both cases, all interaction in calling dialog is done via the CLI. Both variants otherwise operate exactly the same way

**At some point in the future, the `.app` bundle will probably go away. The command line utility app was introduced with v1.3.0`.**

### .APP
The **Dialog.pkg** installer from the [releases](https://github.com/bartreardon/Dialog-public/releases) page will install Dialog to `/Applications/Utilities/Dialog.app`.

To call Dialog from your script, you will need to call the full path:

`$ /Applications/Utilities/Dialog.app/Contents/MacOS/Dialog --title ...`

### CLI
The **dialog_cli.pkg** installer from the [releases](https://github.com/bartreardon/Dialog-public/releases) page will install Dialog to `/usr/local/bin/dialog` which should also be in the default `$PATH` on macOS

To call dialog from your script, you can use the full path or rely on `$PATH`

`$ dialog --title ...`

or

`$ /usr/local/bin/dialog --title ...`

See the [Command Line Options](https://github.com/bartreardon/Dialog-public/wiki/Command-Line-Options) page for a full list of options available or call dialog with the `--help` option.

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

## Features that will _not_ be added or have no plans to add

* Notifications - You should look to either [Yo](https://github.com/sheagcraig/yo) or [Notifier](https://github.com/dataJAR/Notifier), both excellent notification apps.
* Any progress or onboarding type screens or data input.  

# Contact

You can reach the author over at the [Macadmins slack](https://www.macadmins.org/slack) (username @bartreardon - usually hanging out in #anzmac) however please limit any support queries or general questions to github, at the very least so your problem can be tracked and addressed. Thank you 😃
