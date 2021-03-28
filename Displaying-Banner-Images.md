
Use the `-n` or `--bannerimage` command line option to specify an image to use at the top of the dialog.

Example:

`--bannerimage /path/to/some/image.png`

`-n /path/to/some/image.png`

**Using a banner image will disable the display of the icon image area. This is the equivalent of using the `--hideicon` option**

## Basic Use

Dialog accepts images in png and jpg formats and displays the specified image in the banner area. The banner image is 150pt high and spans the width of the dialog window. In conjunction with the `-s` or `--small` option the banner image is limited to 100pt high

The image display area ratio is 17:3. For best results, use an image size of `2125x375` or `2125x250` if displaying a small dialog window.

Any size image can be used, however the image will be re-sized to fit width and height and is anchored on the 0,0 pixel. For example, if using an image 2200x375, the rightmost 75 pixels will be cropped out. Likewise using images with a height greater than 300 will result in the image below the first 300 pixels being cropped. 

## Examples

Small

<img width="727" alt="Banner Image Small" src="https://user-images.githubusercontent.com/3598965/112744135-fcb77c00-8fe8-11eb-8fac-437c86872eae.png">

Regular

<img width="932" alt="Banner Image Regular" src="https://user-images.githubusercontent.com/3598965/112744143-0e991f00-8fe9-11eb-8817-020480f6374d.png">

Big

<img width="1137" alt="Banner Image Big" src="https://user-images.githubusercontent.com/3598965/112744146-1bb60e00-8fe9-11eb-816d-123c608ecda5.png">