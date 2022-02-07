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

## Custom Window Sizes (v1.6.0+)

Dialog can now be any size you want instead of the default, `--small` or `--big` options.

`--width` and `--height` can be used to define the dialog size of choice. Content will resize to fit.

v1.9.0+ support the use of `%` as a function of the current screen size, e.g. `--width 50%` will set the dialog width to 50% of the current screen resolution.

![image](https://user-images.githubusercontent.com/3598965/129476080-a708fe71-c566-4caf-8323-899e5dbdcc2b.png)

