Dialog is pretty boring by itself. Use the following commandline options to spruce it up a bit.

    --title             Set the Dialog title
                        Text over 40 characters gets truncated
    
    --message           Set the dialog message
                        Message length is up to approximately 80 words
    
    --icon              Set the icon to display
                        Acceptable Values:
                        file path to png or jpg           -  "/file/path/image.[png|jpg]"
                        file path to Application          -  "/Applications/Chess.app"
                        URL of file resource              -  "https://someurl/file.[png|jpg]"
                        builtin                           -  info | caution | warning
                        if not specified, default icon will be used
                        Images from either file or URL are displayed as roundrect if no transparancy

    --overlayicon       Set an image to display as an overlay to --icon
                        image is displayed at 1/2 resolution to the main image and positioned to the bottom right
                        Acceptable Values:
                        file path to png or jpg           -  "/file/path/image.[png|jpg]"
                        file path to Application          -  "/Applications/Chess.app"
                        URL of file resource              -  "https://someurl/file.[png|jpg]"
                        builtin                           -  info | caution | warning
                        
    --infoicon          (Deprecated - use "--icon info" instead) Built in. Displays person with questionmark as the icon

    --cautionicon       (Deprecated - use "--icon caution" instead) Built in. Displays yellow triangle with exclamation point

    --warningicon       (Deprecated - use "--icon warning" instead) Built in. Displays red octagon with exclamation point
            
    --hideicon          hides the icon from view
                        Doing so increases the space available for message text to approximately 100 words

    --button1text       Set the label for Button1
                        Default label is "OK"
                        Bound to <Enter> key

    --button1action     Set the action to take.
                        Accepts URL
                        Default action if not specified is no action
                        Return code when actioned is 0

    --button2           Displays button2 with default label of "Cancel"
        OR
    --button2text       Set the label for Button1
                        Bound to <ESC> key

    --button2action     Return code when actioned is 2
                        -- Setting Custom Actions For Button 2 Is Not Implemented at this time --

    --infobutton        Displays button2 with default label of "More Information"
        OR
    --infobuttontext    Set the label for Information Button
                        If not specified, Info button will not be displayed
                        Return code when actioned is 3

    --infobuttonaction  Set the action to take.
                        Accepts URL
                        Default action if not specified is no action

    --moveable          Let window me moved around the screen. Default is not moveable

    --ontop             Make the window appear above all other windows even when not active

    --big               Makes the dialog 125% bigger than normal. More room for message text

    --small             Makes the dialog 75% smaller. Less room for message text.

    --version           Prints the app version

    --help              Prints this text

    --showlicense       Display the Software License Agreement for Dialog