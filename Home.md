Welcome to the term-notify wiki!

### How to use
term-notify is a minimalistic notification utils that creates toast notifications.

To use it simply click the gear button and click `New channel`

![Registering a new channel](http://tgckpg.github.io/term-notify/actions.png)

If successful, you'll immediately receive a toast notification implying a channel registration for your device has been successfully created and ready for use.

![Registration Success Notifaction](http://tgckpg.github.io/term-notify/notification.png)

If you are familiar with UNIX-like environment. There is a curl `Hello world` sample on each channel item.

![Channel Iteml](http://tgckpg.github.io/term-notify/channel item.png)

Right-click copy this and paste it to your terminal. You can send notifications with the following parameters:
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

The format of the xml can be found [here](https://msdn.microsoft.com/en-us/library/windows/apps/hh761494.aspx)

### Creating your own notification server
See [term-notify-server](https://github.com/tgckpg/term-notify-server)