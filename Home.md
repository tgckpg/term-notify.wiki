Welcome to the term-notify wiki!

If you are like me. Who loves the power of Linux and Windows' aesthetics. ( Especially the notification ribbon ). This is an app made just for sending notifications from your linux machine to your windows device! ( actually, it is just a POST request for sending notifacitons )

It uses the Windows Notification Services. So it is both low footprint & battery-friendly.

### How to use
term-notify is a minimalistic notification utils that creates toast notifications.

To use it right-click any channel under the service tab. The click `New channel`

![Registering a new channel](http://tgckpg.github.io/term-notify/actions.png)

If successful, you'll immediately receive a toast notification implying a channel registration for your device has been successfully created and ready for use.

![Registration Success Notifaction](http://tgckpg.github.io/term-notify/notification.png)

Once a channel is successfully registered, go to the channels tab. You can right-click to copy sample code to send notifications.

![Channel Item](http://tgckpg.github.io/term-notify/channel%20item.png)

There is a curl `Hello world` sample on each channel item. Try copy and paste it to your terminal. You can send notifications with the following parameters:
```
id // Your channel id, should be kept only to yourself
action = deliver // The action to tell the server what to do, use "deliver" to send a notification
title // title of the message
message // content of the message
```

You can also send a notification using xml format.
```
id // Channel id
action = deliver
xml = // your xml content
```

Here is a sample bash function I used to send Xml-based notifications:
```bash
# notify <title> <message>
function notify {

    # Registered receipient
    RCPT="ffffffff-ffff-ffff-ffff-ffffffffffff"

    # Custom message with avatar
    TOAST=$( echo "
<toast>
    <visual>
        <binding template=\"ToastImageAndText02\">
            <image id=\"1\" src=\"https://file.astropenguin.net/blog/avatars/penguin.png\" alt=\"image1\"/>
            <text id=\"1\">$1</text>
            <text id=\"2\">$2</text>
        </binding>
    </visual>
</toast>
" | perl -pe 's/([^a-zA-Z0-9_.!~*()'\''-])/sprintf("%%%02X", ord($1))/ge' )

    # Go!
    curl https://notify.astropenguin.net/ --data "id=$RCPT&action=deliver&xml=$TOAST"
}
```

The format of the xml can be found [here](https://msdn.microsoft.com/en-us/library/windows/apps/hh761494.aspx)

### Adding Services
![new service](http://tgckpg.github.io/term-notify/new%20service.png)

To add a Service provider. Click on the gear button, then click `Add Service`

![new service](http://tgckpg.github.io/term-notify/new%20service%20dialog.png)

* Name - the name of this serivce, must be unique
* Uri - The Uri is the ServiceUri for sending notification messages & registering channels.
* Param - additional parameters to be sent with each request ( POST ), please ends your string with `&`. e.g. "username=penguin&"

### Create your own service provide
See the server side project [term-notify-server](https://github.com/tgckpg/term-notify-server)

### Support this project
Feel free to file pull request anytime. If it is good I'll merge ASAP!  
Remember, keep your code clean;)