Dialog is pretty boring by itself. Use the following commandline options to spruce it up a bit.

    -t, --title <text>
                Set the Dialog title
                Text over 40 characters gets truncated
                Default Title is "An Important Message"
    
    -m, --message <text>
                Set the dialog message
                Message length is up to approximately 80 words
    
    -i, --icon <file> | <url>
                Set the icon to display
                Acceptable Values:
                file path to png or jpg           -  "/file/path/image.[png|jpg]"
                file path to Application          -  "/Applications/Chess.app"
                URL of file resource              -  "https://someurl/file.[png|jpg]"
                builtin                           -  info | caution | warning

                if not specified, default icon will be used
                Images from either file or URL are displayed as roundrect if no transparancy

    -y, --overlayicon <file> | <url>
                Set an image to display as an overlay to --icon
                image is displayed at 1/2 resolution to the main image and positioned to the bottom right
                Acceptable Values:
                file path to png or jpg           -  "/file/path/image.[png|jpg]"
                file path to Application          -  "/Applications/Chess.app"
                URL of file resource              -  "https://someurl/file.[png|jpg]"
                builtin                           -  info | caution | warning
    
    -h, --hideicon
                Hides the icon from view
                Doing so increases the space available for message text to approximately 100 words

    --button1text <text>
                Set the label for Button1
                Default label is "    OK    "
                Bound to <Enter> key

    --button1action <url>
                Set the action to take.
                Accepts URL
                Default action if not specified is no action
                Return code when actioned is 0

    --button1shellaction <command>
                << EXPERIMENTAL >>
                Runs the specified shell command using zsh
                Command input and output is not sanitised or checked.
                If your command fails, Dialog still exits 0

    -2, --button2
                Displays button2 with default label of "Cancel"
        OR

    --button2text <text>
                Set the label for Button1
                Bound to <ESC> key

    --button2action <url>
                Return code when actioned is 2
                -- Setting Custon Actions For Button 2 Is Not Implemented at this time --

    -3, --infobutton
                Displays info button with default label of "More Information"
        
        OR

    --infobuttontext <text>
                Set the label for Information Button
                If not specified, Info button will not be displayed
                Return code when actioned is 3

    --infobuttonaction  <url>
                Set the action to take.
                Accepts URL
                Default action if not specified is no action

    -o, --moveable
                Let window me moved around the screen. Default is not moveable

    -p, --ontop
                Make the window appear above all other windows even when not active

    -b, --big
                Makes the dialog 25% bigger than normal. More room for message text

    -s, --small
                Makes the dialog 25% smaller. Less room for message text.

    -v, --version
                Prints the app version

    -l, --showlicense
                Display the Software License Agreement for Dialog

    --help
                Prints this text