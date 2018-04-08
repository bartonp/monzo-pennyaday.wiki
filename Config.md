# Default Config
```
[settings]
minimum_amount=500
steal_from_coin_jar=1
timezone=Europe/London
offset=2

[notification]
title=Minimum not met for Penny a Day Challenge
image_url=http://i.imgur.com/6RTnUwK.gif
body=You need at least £{pence:.02f} to run penny a day

[saving]
company=bartonp
app=saving
```

# Settings
* `minimum_amount` is the smallest amount required in pence after the transaction set. Defaults to 500/£5
* `steam_from_coin_jar` is to take the money from coin jar if you don't have enough. Defaults to True
* `timezone` is the timezone that you would like to use to be a day. Defaults to Europe/London
* `offset` is an offset in minutes between your servers time and the one that monzo uses. Default is 2 minutes

# Notification
* `title` is the title to use in the notification
* `image_url` is the url to an image to use as the icon in the notification
* `body` is the body of the notification

# Saving
This is to configure the saving of where the database goes to