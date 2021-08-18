Use the `-m` or `--message` command line option to specify what you would like in the Dialog title area.

Example:

`--message "This is the detail of an Important Message that you should read"`

`-m "This is the detail of an Important Message that you should read"`

The message area can take up either 2/3 of the width of the Dialog window or the full width if the icon area is not being shown

Messages will line wrap if they go beyond the width of the display area and will scroll if they go beyond the total available display area (versions of dialog prior to v1.5.0 will truncate if they go beyond the total available display area)

With an icon being displayed the message area is 80 characters wide. Without an icon this extends to 90 characters wide.

![Dialog Message Display showing 80x9 message area](https://user-images.githubusercontent.com/3598965/111853324-a1ddaf00-896e-11eb-812a-dedf29e6c19a.png)

![Dialog Message Display showing 90x9 message area](https://user-images.githubusercontent.com/3598965/111853334-b457e880-896e-11eb-99e4-9022ed06a376.png)

The only formatting option supported at this stage is adding newlines

e.g. `--message "This is the detail of an Important Message that you should read\nThis is some more detail on a new line\n\nEntering two \\n characters will help space things out"`

![Dialog Message Display example using newlines](https://user-images.githubusercontent.com/3598965/111853451-2b8d7c80-896f-11eb-8397-e54c92cf4056.png)

## Markdown support (New from v1.5.0)

In version 1.5.0 or newer you can specify markdown in your message text to modify the presentation.

Supported markdown follows the [CommonMark Spec](https://spec.commonmark.org/current/)

Examples:

`dialog --message "Text can include **bold** and _italics_`

`dialog --message "### Heading 3"`

`dialog --message " * point 1\n * point 2\n * point 3"`

`dialog --message "[A link that will open in the default browser](https://some.link.com/)"`

`dialog --message "\![Inline images are also supported](https://upload.wikimedia.org/wikipedia/commons/8/85/Logo-Test.png)"`

**Caution** - When using inline images, you must escape the leading `!` as `\!` otherwise your shell may interpret it as a command.

Suffice to say, things can get a bit crazy so use markdown sparingly

## Displaying Images (New from v1.6.0)

Images can be displayed in place of a message

```
-g, --image  <file> | <url>
  Display an image instead of a message.
  Images will be resized to fit the available display area

    --imagecaption <text>
    Text that will appear underneath the displayed image.
```

Any supported image format can be passed in either as a `<file>` or `<url>`

Example:

<img width="932" alt="image" src="https://user-images.githubusercontent.com/3598965/129476046-5b0cdef0-346b-4af6-a0eb-e8e72c72715d.png">




