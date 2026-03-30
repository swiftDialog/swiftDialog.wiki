> ### ⚠️ New Documentation ⚠️
> 
> This page is no longer being updated. 
> This page is now hosted at [https://swiftdialog.app](https://swiftdialog.app)

# Getting Started with swiftDialog

`dialog -s --title "Welcome to swiftDialog" --message "Hi There.  <br>It's really nice to see you 🙂"`

<img width="450" alt="image" src="https://github.com/user-attachments/assets/1a06df20-860f-4c0c-bd14-cdb572604048">

swiftDialog's purpose is intended as a helper utility for macadmins to use via script to display a dialog to present information to a user and report the action the user took which can be later used for more script processing or simply used to display some piece of information.

swiftDialog accepts input from the command line with one or more [command line options](https://github.com/swiftDialog/swiftDialog/wiki/Command-Line-Options) to tell swiftDialog what to display and how to display it.

There are a number of options available that can be used to customise what you want to show that can range from the very simplistic informational display to more complex processing with text entry, dropdown list, image display and more.

## Running swiftDialog

The **.pkg** installer from the [releases](https://github.com/swiftDialog/swiftDialog/releases) page will install swiftDialog to `/usr/local/bin/dialog` which should also be in the default `$PATH` on macOS

To call dialog from your script, you can use the full path or rely on `$PATH`

`$ dialog --title ...`

or

`$ /usr/local/bin/dialog --title ...`

At the most basic level, dialog can simply use the `--title` and `--message` command line options to present a dialog with the desired message.

swiftDialog can perform much more than that though and you should  read the [Command Line Options](https://github.com/swiftDialog/swiftDialog/wiki/Command-Line-Options) page for a full list of options available or call dialog with the `--help` option.

## Requirements:

### macOS

swiftDialog is a universal binary app written using SwiftUI. From version 2.3, swiftDialog requires macOS 12.

The last version that supports macOS 11 is [v2.2.1](https://github.com/swiftDialog/swiftDialog/releases/tag/v2.2.1).

### Read more about:

[Customising swiftDialog's Title](https://github.com/swiftDialog/swiftDialog/wiki/Customising-the-Title)

[Customising swiftDialog's Message Display](https://github.com/swiftDialog/swiftDialog/wiki/Customising-the-Message-area)

[Customising the image displayed in swiftDialog's Icon area](https://github.com/swiftDialog/swiftDialog/wiki/Customising-the-Icon)

[Adding a Banner Image](https://github.com/swiftDialog/swiftDialog/wiki/Displaying-Banner-Images)

[Customising the Buttons and Button Behaviour](https://github.com/swiftDialog/swiftDialog/wiki/Buttons-and-button-behaviour)

<details>

<summary>Additional Features</summary>

 - [Info Box](Info-Box)

 - [Banner Images](Displaying-Banner-Images)

 - [Help Message](Help-Message)

 - [Dropdowns and Radio buttons](Select-Lists-and-Radio-Buttons)

 - [Text Entry](Textfields)

 - [Checkboxes](Checkboxes)

 - [Timer with Progress Bar](Timer-and-Progress-Bar)

 - [Window Size and Behaviour](Window-Size-and-Behaviour)

 - [Full Screen Mode](Full-Screen)

 - [Presentation Mode](Presentation)

 - [Lists of items](Item-Lists)

 - [System Notifications](Notifications)

 - [Modifying CMD+Q](Modifying-command-q-behaviour)

 - [Builtin Variables](Builtin-Variables)

</details>

# Support

swiftDialog was started in part as a learning exercise in how to write applications using SwiftUI and partly to satisfy a need for a way to communicate information to mac users in a style that I liked.

Support can be offered by [creating an issue](https://github.com/swiftDialog/swiftDialog/issues). Feature requests are also welcome.

# Contact

You can reach the author over at the [Macadmins slack](https://www.macadmins.org/slack) in the #swiftdialog channel (username @bartreardon - usually hanging out in #anzmac) however please limit any support queries or general questions to github, at the very least so your problem can be tracked and addressed. Thank you 😃
