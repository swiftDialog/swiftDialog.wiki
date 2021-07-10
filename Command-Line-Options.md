Dialog is pretty boring by itself. Use the following commandline options to spruce it up a bit.

    Dialog version 1.3.3 ©2021 Bart Reardon

    OPTIONS:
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

    -f, --fullscreen
                Uses full screen view.
                In this view, only banner, title, icon and message are visible.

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

    -n, --bannerimage <file> | <url>
                Shows a banner image at the top of the dialog
                Banners images fill the entire top width of the window and are resized to fill, positioned from
                the top left corner of the image.
                Specifying this option will imply --hideicon
                Recommended Banner Image size is 850x150.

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

    --selecttitle <text>
                Title for dropdown selection

    --selectvalues <text><csv>
                List of values to be displayed in the dropdown, specivied in CSV format
                e.g. "Option 1,Option 2,Option 3"

    --selectdefault <text>
                Default option to be selected (must match one of the items in the list)

                If specified, the selected option will be sent to stdout in two forms:
                  SelectedOption - Outputs the text of the option seelcted
                  SelectedIndex  - Outputs the index of the option selected, starting at 0

                  example output b:
                    SelectedOption: Option 1
                    SelectedIndex: 0

                Output of select items is only shown if Dialog's exit code is 0

    --titlefont <text>
                Lets you modify the title text of the dialog.

                Can accept up to three parameters, in a comma seperated list, to modify font properties. 
                
                    color,colour=<hex_value>  - specified in hex format, e.g. #00A4C7

                    size=<float>              - accepts any float value.

                    weight=<text>             - accepts any of the following values:
                        thin
                        light
                        regular
                        medium
                        heavy
                        bold (default)

                Example: "colour=#00A4C7,weight=light,size=60"

    -o, --moveable
                Let window me moved around the screen. Default is not moveable

    -p, --ontop
                Make the window appear above all other windows even when not active

    -b, --big
                Makes the dialog 25% bigger than normal. More room for message text

    -s, --small
                Makes the dialog 25% smaller. Less room for message text.

    -j, --json
                Outputs any results in json format for easier processing
                (currently limited to dropdown item selections)

    -v, --version
                Prints the app version

    -l, --showlicense
                Display the Software License Agreement for Dialog

    --help
                Prints this text