# ToastNotification
ToastNotifications is a small library allows you to use Windows 10 Notifications in Windows 7 or previous. Of course, this is not a real notifications system but a system to display custom events like they are real notifications.
There are three kind of notifications:
* Simple Notification
* Accept Notification
* Choose Notification

## How does it work?
You can choose to show default notifications style or using custom color for background, text and time to live for the all notifications.
But how can you use to start notifications?

That's easier done than said, just instantiate the object of class **Notifications**

`Notifications notifications = new Notifications();`


And then you could show the notification popup

`notifications.Show("Test Notification", "This is a notification test for GitHub Friends\nSays \"Hello Friends!\"", this.Icon.ToBitmap());`

![Simple Notification](http://i65.tinypic.com/28tuvjc.png)
