Dialog is pretty boring by itself. Use the following commandline options to spruce it up a bit.

you can also optionally configure dialog using [JSON](https://github.com/bartreardon/Dialog/wiki/Using-JSON-to-specify-Dialog-options) 

   
`swiftDialog version 2.1.0.4148 ©2022 Bart Reardon`

## Basic Options 

    -t, --title <text>
                Set the Dialog title
                Text beyond the length of the title area will get truncated
                Default Title is "An Important Message"
                Use keyword "none" to disable the title area entirely

    --subtitle <text>
                Text to use as subtitle when sending a system notification (see --notification)

    --titlefont <text>
                Lets you modify the title text of the dialog.

                Can accept up to three parameters, in a comma seperated list, to modify font properties.

                    color,colour=<text><hex>  - specified in hex format, e.g. #00A4C7
                                                Also accepts any of the standard Apple colours
                                                black, blue, gray, green, orange, pink, purple, red, white, yellow
                                                default if option is invalid is system primary colour

                    size=<float>              - accepts any float value.

                    name=<fontname>           - accepts a font name or family
                                                list of available names can be determined with --listfonts

                    weight=[thin | light | regular | medium | heavy | bold]
                        default is bold

                Example1: "colour=#00A4C7,weight=light,size=60"
                Example2: "name=Chalkboard,colour=#FFD012,size=40"
    
    -m, --message <text>
                Set the dialog message
                Messages can be plain text or can include Markdown
                Markdown follows the CommonMark Spec https://spec.commonmark.org/current/
                The message can be of any length. If it is larger than the viewable area
                The message contents will be presented in  scrolable area.

    --messagealignment [left | centre | center | right]
                Set the message alignment.
                Default is 'left'

    --messageposition [top* | centre | center | bottom*]
                Set the message position.
                
                * the only supported option at this time is [center]
                
    --messagefont <text>
                Lets you modify the message text of the dialog.

                Can accept up to three parameters, in a comma seperated list, to modify font properties.

                    color,colour=<text><hex>  - specified in hex format, e.g. #00A4C7
                                                Also accepts any of the standard Apple colours
                                                black, blue, gray, green, orange, pink, purple, red, white, yellow
                                                default if option is invalid is system primary colour

                    size=<float>              - accepts any float value.

                    name=<fontname>           - accepts a font name or family
                                                list of available names can be determined with --listfonts

                    weight=[thin | light | regular | medium | heavy | bold]
                        default is regular

                Example1: "colour=#00A4C7,weight=light,size=60"
                Example2: "name=Chalkboard,colour=#FFD012,size=40"

                ## CAUTION : Results may be unexpected when mixing font names and weights with markdown

    --notification
                Send a system notification
                Accepts the following arguments:
                  --title <text>
                  --subtitle <text>
                  --message <text> (as plain text. newlines supported as \n)
                  --icon <image> *

                * <image> must refer to a local file or app bundle. remote images sources are not supported.

    --webcontent
                Display a web page
    
    -g, --image  <file> | <url>
                Display an image instead of a message.
                Images will be resized to fit the available display area

                --imagecaption <text>
                    Text that will appear underneath the displayed image.

    --video  <file> | <url>
                Display a video instead of a message.
                Videos will be resized to fit the available display area without clipping the video
                Default dialog window size is changed to 900.0 x 600.0
                

                --videocaption <text>
                    Text that will appear underneath the displayed video.

                --autoplay
                    Will force the video to start playing automatically.
    
    -i, --icon <file> | <url>
                Set the icon to display
                Acceptable Values:
                file path to png or jpg           -  "/file/path/image.[png|jpg]"
                file path to Application          -  "/Applications/Chess.app"
                URL of file resource              -  "https://someurl/file.[png|jpg]"
                SF Symbol                         -  "SF=sf.symbol.name"
                builtin                           -  info | caution | warning

                if not specified, default icon will be used
                Images from either file or URL are displayed as roundrect if no transparancy

                "none" can also be specified to not display an icon but maintain layout (see also --hideicon)

    --iconsize
                Will render the icon with the specified size.
                Default size is 150

    --centreicon
                re-positions the icon to be in the centre, between the title and message areas

    -y, --overlayicon <file> | <url>
                Set an image to display as an overlay to --icon
                image is displayed at 1/2 resolution to the main image and positioned to the bottom right
                Acceptable Values:
                file path to png or jpg           -  "/file/path/image.[png|jpg]"
                file path to Application          -  "/Applications/Chess.app"
                URL of file resource              -  "https://someurl/file.[png|jpg]"
                SF Symbol                         -  "SF=sf.symbol.name"
                builtin                           -  info | caution | warning

            When Specifying SF Symbols for icon or overlay icon, additional parameters for colour and weight are available:
            additionl parameters are seperated by comma

                "SF=sf.symbol.name,colour=<text><hex>,weight=<text>"

                SF Symbols - visit https://developer.apple.com/sf-symbols/ for details on over 3,100 symbols

                color,colour=<text><hex>          - specified in hex format, e.g. #00A4C7
                bgcolor,bgcolour=<text><hex>
                palette=<text><hex>               - palette accepts up to three colours for use in multicolour
                                                    SF Symbols
                                                    Use comma seperated values, e.g. palette=red,green,blue

                                                  Also accepts any of the standard Apple colours
                                                  black, blue, gray, green, orange, pink, purple, red, white,
                                                  yellow, mint, cyan, indigo or teal

                                                  default if option is invalid is system primary colour

                                                  bgcolour, bgcolor will set the background colour of the icon overlay
                                                    when SF Symbols are used

                                                  - Special colour "auto".
                                                  When used with a multicolor SF Symbol, the symbols
                                                    default colour scheem will be used
                                                  ** If used with a monochrome SF Symbol **
                                                  ** it will default to black and will not respect dark mode **

                weight=<text>                     - accepts any of the following values:
                                                   thin (default), light, regular, medium, heavy, bold

    -h, --hideicon
                Hides the icon from view
                Doing so increases the space available for message text
    
    --button1text <text>
                Set the label for Button1
                Default label is "OK"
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
                If your command fails, swiftDialog still exits 0

    --button1disabled
                Launches swiftDialog with button1 disabled
                To re-enable, send `buton1: enable` to the dialog command file.

    -2, --button2
                Displays button2 with default label of "Cancel"
        OR

    --button2text <text>
                Set the label for Button1
                Bound to <ESC> key

    --button2action <url>
                Return code when actioned is 2
                -- Setting Custon Actions For Button 2 Is Not Implemented at this time --

    --button2disabled
                Launches swiftDialog with button2 disabled
                To re-enable, send `buton2: enable` to the dialog command file.

    -3, --infobutton
                Displays info button with default label of "More Information"

        OR

    --infobuttontext <text>
                Set the label for Information Button
                If not specified, Info button will not be displayed

    --infobuttonaction  <url>
                Set the action to take when clicking infobutton. Setting this option prevents the info
                button from triggering a dialog exit
                Default action if not specified is to exit with return code 3

    --infotext (<text>)
                Will display the specified text in place of the info button
                If no text is supplied, will display the current swiftDialog version

    --infobox (<text>)
                Will display the specified text in the area underneath the icon when icon is being displayed on the left.
                If icon is hidden or displayed centered, infobox will not show
                Markdown is supported

    --helpmessage (<text>)
                Will display a help icon to the right of the the default button
                When clicked, contents of the help message will be displayed as a popover
                Supports markdown for formatting.

    --quitoninfo
                Will tell swiftDialog to quit when the info button is selected
                Return code when actioned is 3

## Advanced Options 
    
    -f, --fullscreen
                Uses full screen view.
                In this view, only banner, title, icon and the message area are visible.

    --blurscreen
                Will blur the background of the display while swiftDialog is showing

    --progress <int>
                Makes an interactive progress bar visible with <int> steps.
                To increment the progress bar send "progress: <int>" command to the dialog command file

    --progresstext <text>
                Initiate the progress text are with some useful content.
                To update progress text send "progresstext: <text>" command to the dialog command file

    --commandfile <file>
                Sets the path to the command file swiftDialog will read from to receive updates
                Default file is /var/tmp/dialog.log

    -n, --bannerimage <file> | <url>
                Shows a banner image at the top of the dialog
                Banners images fill the entire top width of the window and are resized to fill, positioned from
                the top left corner of the image.
                Specifying this option will imply --hideicon
                Recommended Banner Image size is 850x150.

    --bannertitle (<text>)
                Title is displayed on top of the banner image.
                Title font color is set to "white" by default.
                
                Additional --titlefont paramater "shadow=<bool>". When set to true,
                displays a drop shadow underneath the text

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

                Output of select items is only shown if swiftDialog's exit code is 0

                Multiple dropdown caluse, titles and default selections can be specified as required.
                Associations are made in the order they are presented on the command line
                Or use json formatting for more direct control. for example:

                "selectitems" : [
                    {"title" : "Select 1", "values" : ["one","two","three"]},
                    {"title" : "Select 2", "values" : ["red","green","blue"], "default" : "red"}
                ]

                When using multiple dropdown lists, output will be in the form:
                <title> : <value>
                <title> index : <index_value>

    --textfield <text>(,required,secure,prompt="<text>")
                Present a textfield with the specified label
                When swiftDialog exits the contents of the textfield will be presented as <text> : <user_input>
                in plain or as json using [-j, --json] option
                Multiple textfields can be specified as required.

                Modifiers available to text fields are:
                    secure     - Presends a secure input area. Contents of the textfield will not be shown on screen
                    required   - swiftDialog will not exit until the field is populated
                    prompt     - Pre-fill the field with some prompt text (prompt text will not be returned, macOS 12+ only, macOS 11 safe)
                    regex      - Specify a regular expression that the field must satisfy for the content to be accepted.
                    regexerror - Specify a custom error to display if regex conditions are not met

                modifiers can be combined e.g. --textfield <text>,secure,required
                                               --textfield <text>,required,prompt="<text>"
                                               --textfield <text>,regex="\d{6}",prompt="000000",regexerror="Enter 6 digits"
                (secure fields cannot have the prompt modifier applied)

    --checkbox <text>
                Present a checkbox with the specified label
                When swiftDialog exits the status of the checkbox will be presented as <text> : [true|false]
                in plain or as json using [-j, --json] option
                Multiple checkboxes can be specified as required.

    --listitem <text>
                Creates a list item with the specified text as the item title.
                Multiple items can be added by specifying --listitem multiple times

                Alternatly, specify a list item with either of the follwoing JSON formats (in conjunction with --jsonfile or jsonstring:
                Simple:
                {
                  "listitem" : ["Item One", "Item Two", "Item Three", "Item Four", "Item Five"]
                }

                Advanced:
                {
                  "listitem" : [
                    {"title" : "<text>", "status" : "<status>", "statustext" : "<text>"},
                    {"title" : "<text>", "status" : "<status>", "statustext" : "<text>"}
                  ]
                }

                <status> can be one of "wait", "success", "fail", "error" or "pending"
                and will display an apropriate icon in the status area.

                Updates to items in the list can be sent to the command file specified by --commandfile:
                Clear an existing list:
                    list: clear
                Create a new list:
                    list: <csv>
                Update a list item (simple):
                    listitem: <title>: [<text>|<status>]
                Update a list item (advanced):
                    listitem: [title: <title>|index: <index>], status: <status>, statustext: <text>
                Add an item to the end of the current list:
                    listitem: add: , title: <text>, status: <status>, statustext: <text>
                Delete an item (one of):
                    listitem: index: <index>, delete:
                    listitem: title: <text>, delete:

                <index> starts at 0

    -bg, --background <file>
                Displays the selected file as a background image.
                If the image is larger than the default dialog size (820x380) and no window size options are given (specifically window height),
                the dialog window height will be adjusted so the image fills the entire window width, 820 by default or if specified using --width

    -ba, --bgalpha <number>
                Number between 0 and 1
                0 is fully transparant
                1 is fully opaque
                Default is 0.5
                
    -bp, --bgposition [topleft | left | bottomleft | top | center/cetre | bottom | topright | right | bottomright]
                Positions the background image in the window.
                Default is center

    -bf, --bgfill [fill | fit]
    -bs, --bgscale [fill | fit]
                fill - resizes the image to fill the entire window. Image will be truncated if necessary
                fit  - resizes the image to fit the window but will not truncate
                Default is none which will display the image at its native resolution


    --width <number>
                Sets the width of the dialog window to the specified width in points

    --height <number>
                Sets the height of the dialog window to the specified height in points

    --position [topleft | left | bottomleft | top | center/centre | bottom | topright | right | bottomright]
                Poitions the dialog window a the the defined location on the screen

    --timer (<seconds>)
                Replaces default button with a timer countdown after which swiftDialog will close with exit code 4
                Default timer value is 10 seconds
                Optional value <seconds> can be specified to the desired value

                If used in conjuction with --button1text the default button
                will be displayed but will be disabled for the first 3 seconds of the timer, after which it
                becomes active and can be used to dismiss swiftDialog with the standard button 1 exit code of 0

    --hidetimerbar
                Will hide the timer bar. swiftDialog will close after time specified by --timer
                Default OK button is displayed. This is to prevent persistant or unclosable dialogs of unknown duration.

    -o, --moveable
                Let window me moved around the screen. Default is not moveable

    -p, --ontop
                Make the window appear above all other windows even when not active

    -b, --big
                Makes the dialog 25% bigger than normal. More room for message text

    -s, --small
                Makes the dialog 25% smaller. Less room for message text.

    --mini
                Presents a mini mode dialog of fixed size, presenting title, icon and message, limited to two lines.
                Button 1 and 2 with modofocations are available.
                When used with --progress, buttons are replaced by progress bar and progress text.
                    * In this presentation, quitting the dialog is acheived with use of the command file.

    -j, --json
                Outputs any results in json format for easier processing
                (for dropdown item selections and textfield responses)

    --jsonfile <file>
                Use JSON formatted data file as input instead of command line paramaters

                Uses the same naming convention as the long form command line options
                e.g.
                {
                    "title" : "Title here",
                    "message" : "Message here"
                }

                "image" and "checkbox" can accept an array of multiple values
                e.g.
                {
                    "checkbox" : [{
                        "label" : "Option 1",
                        "checked" : true,
                        "disabled" : true
                    },
                    ...]
                    "image": [{
                        "imagename": "<image>",
                        "caption": "<caption>"
                    },
                    ...]
                }

                "textfield" can specify multiple valuse as a simple array:
                e.g.
                {
                    "textfield": ["Text Entry 1", "Text Entry 2", "Text Entry 3"]
                }

    --jsonstring <text>
                Same data format as --jsonfile but passed in as a string on the command line without
                requiring an intermediate file.

    --quitkey <char>
                Use the specified character as the command+ key combination for quitting instead of "q".
                Capitol letters can be used in which case command+shift+<key> will be required


    -d, --ignorednd
                Will ignore user Do Not Disturb setting
                    (Do Not Disturb detection only works in macOS 11)


    -jh, --jh
                Switches all command line options to accept jamfHelper style options
                Useful for using as a drop in replacement for jamfHelper in existing scripts
                    replace "/path/to/jamfHelper" with "/path/to/dialog -jh"
                Does not (yet) support the following:
                    -windowType hud
                    -showDelayOptions
                    -alignDescription, -alignHeading, -alignCountdown
                    -iconSize
                swiftDialog will do its best to display jamfHelper content in a swiftDialog-esque way.
                Any unsupported display options will be ignored.
                    
    -v, --version
                Prints the app version

    -l, --licence
                Display the Software Licence Agreement for swiftDialog

    --help
                Prints this text