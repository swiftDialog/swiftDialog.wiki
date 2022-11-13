## Notifications

swiftDialog 2.0 allows you to send basic system notifications using to new `--notification` argument in indicate that swiftDialog should send a susyem notification instead of showing a window.

Notifications use the same `--title`, `--message` and `--icon` arguments to present text and media.

There is an additional argument `--subtitle` which is also available.

### Use

Sending a basic notification:

`dialog --notification --title "Test Notification" --message "A test notification message"`

![image](https://user-images.githubusercontent.com/3598965/201508706-be8fd3c5-5f06-434c-b97b-b773f6b96bdb.png)

If the message is longer than what the notification can show, the message will be truncated and show elipses `...` to indicate as such. There should also appear a chevron in the top right of the notification when the user hovers over the notification that lets the user expand the contents

![Screenshot 2022-11-13 at 5 26 10 pm](https://user-images.githubusercontent.com/3598965/201508943-f382a961-9a8e-4bc6-98a3-67925d367005.png)

![Screenshot 2022-11-13 at 5 26 15 pm](https://user-images.githubusercontent.com/3598965/201509015-cc6591cc-5e66-4f9f-94bb-d9c0688460e9.png)

Adding a subtitle:

`dialog --notification --title "Test Notification" --message "A test notification message" --subtitle "Test Subtitle"`

![image](https://user-images.githubusercontent.com/3598965/201508719-5f13f9fd-9507-4d6d-81c5-854d6ad4a79b.png)

Including title and subtitle a notification can have up to 5 lines of text. A `\n` character within the message body will create a newline in the notification.

An image can be added with `--icon` and accepts all existing image formats and sources.

![image](https://user-images.githubusercontent.com/3598965/201508767-b091140f-d040-4c86-b16b-d25bcfac8606.png)

When displaying an image, the content of the notification can be expanded by the user

![image](https://user-images.githubusercontent.com/3598965/201508803-29a1a02a-450f-4952-8991-9348dd754b38.png)

_Note: You __cannot__ replace the default icon that is displayed with the notification. Images added using `--icon` will appear within the notification_

