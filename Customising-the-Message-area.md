Use the `-m` or `--message` command line option to specify what you would like in the Dialog title area.

Example:

`--message "This is the detail of an Important Message that you should read"`

`-m "This is the detail of an Important Message that you should read"`

The message area can take up either 2/3 of the width of the Dialog window or the full width if the icon area is not being shown

Messages will line wrap if they go beyond the width of the display area and will truncate if they go beyond the total available display area

With an icon being displayed the message area is 80 characters wide by 9 lines. Without an icon this extends to 90 characters wide generally equating to between 80-100 words without using newlines.

![Dialog Message Display showing 80x9 message area](https://user-images.githubusercontent.com/3598965/111853324-a1ddaf00-896e-11eb-812a-dedf29e6c19a.png)

![Dialog Message Display showing 90x9 message area](https://user-images.githubusercontent.com/3598965/111853334-b457e880-896e-11eb-99e4-9022ed06a376.png)

The only formatting option supported at this stage is adding newlines

e.g. `--message "This is the detail of an Important Message that you should read\nThis is some more detail on a new line\n\nEntering two \\n characters will help space things out"`

![Dialog Message Display example using newlines](https://user-images.githubusercontent.com/3598965/111853451-2b8d7c80-896f-11eb-8397-e54c92cf4056.png)

