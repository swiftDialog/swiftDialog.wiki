The default behaviour of the Dialog window is to be positioned in the centre of the screen and cannot be moved. Other windows can be placed on top. You can change this behaviour with the following command line options.

Either option can be used independently of the other.

## Window Visibility

`-p` or `--ontop`

Use this option to force the dialog window to be always on top. 

## Window position

`-o` or `--moveable`

Use this option to allow the window to be dragged around the screen.

`--position [topleft | left | bottomleft | top | center/centre | bottom | topright | right | bottomright]`

Positions the dialog window a the the defined location on the screen


## Window Size

You can change the size to be larger or smaller than the default depending if you have more or less to say in your message or want to display different sizes on different sized displays.
Images are scaled accordingly. 
Text font size remains the same.

`-b` or `--big`

This makes the window appear ~25% bigger than normal increasing the appearance of the icon display area or

![Dialog Window Big](https://user-images.githubusercontent.com/3598965/111984387-6bb35180-8b5f-11eb-944b-33e102f62b30.png)

`-s` or `--small`

This makes the window appear ~25% smaller than normal

![Dialog Window Small](https://user-images.githubusercontent.com/3598965/111984794-f3995b80-8b5f-11eb-9858-854c838483af.png)

## Mini mode

Mini mode is set passing the `--mini` argument.

Mini mode forces a small window with a modified layout and limited options for displaying content. `--title` is smaller and centered at the top of the window. `--message` is limited to two lines of text. Anything longer will be truncated. `--icon` when visible takes up the left portion of the window and all other content to the right. `--hideicon` and `--icon none` are respected. `--button1text` and `--button2text` are available but the info button is not. 

![image](https://user-images.githubusercontent.com/3598965/183249075-40ca59a2-5fb2-45f2-85bd-fb1c0766c91e.png)

If the `--progress` argument is used, the button area is removed and replaced with a progress bar and a single line of progress text. In order to dismiss the dialog, the command `quit:` must be passed to the command file.

![image](https://user-images.githubusercontent.com/3598965/183249238-cf9416f5-b212-4f14-9db5-333f69d9baaf.png)


## Custom Window Sizes

Dialog can now be any size you want instead of the default, `--small` or `--big` options.

`--width` and `--height` can be used to define the dialog size of choice. Content will resize to fit.

swiftDialog supports the use of `%` as a function of the current screen size, e.g. `--width 50%` will set the dialog width to 50% of the current screen resolution.

![image](https://user-images.githubusercontent.com/3598965/129476080-a708fe71-c566-4caf-8323-899e5dbdcc2b.png)

