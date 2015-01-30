## Open Source Projects
Emoticons
https://www.hipchat.com/emoticons
### An Adium Message Style based on the HipChat theme. 
https://github.com/schisamo/hipchat-adium-message-style <br>
### HipChat Emoticons
http://www.adiumxtras.com/index.php?a=xtras&xtra_id=8130
### HipChat emoticons for Adium 
https://github.com/mindcandy/HipChat-Emoticons
### HipChat emoticon set for Adium. 
https://github.com/thepaul/adium-hipchat-emoticons
### Adds images inline with the message in Adium. 
https://github.com/GRMrGecko/Adinline
### Plugin for adium that cleans up HTML input.
https://github.com/oswell/Adium.HtmlOverXmpp

## XMPP/Jabber support details
http://help.hipchat.com/knowledgebase/articles/64377-xmpp-jabber-support-details <br>

XMPP (aka Jabber) is a common chat protocol that HipChat runs on, as do many other services like Google Talk and Facebook Chat. While we recommend using one of our official clients for the best experience, you can also connect to HipChat using one of the clients below.
Client setup instructions

Note that by using a non-HipChat client you’ll be missing out on some great features: file sharing, inline previews for images, YouTube videos, Tweets, etc, audio/video chat, room creation and management.

### Technical details
*     TLS is required for all connections.
*     The nickname used when joining rooms must match the name on the HipChat account.
*     Valid auth types are jabber:iq:auth and SASL PLAIN.
*     Communication with users from other HipChat groups is not permitted.
*     Connections are expected to be long-lived, so any clients connecting repeatedly may be rate limited.
*     Connections are dropped after 150s of inactivity. We suggest sending a single space (" ") as keepalive data every 60 seconds.
    Room history is automatically sent when joining a room unless your JID resource is “bot”.

In addition, not all features of other XMPP servers are supported.

*     Our server is not federated and will not let you send or receive messages with users on other networks.
*     Roster management is not permitted since it is based on your group’s members.
*     We do not support the Groupchat 1.0 protocol for joining rooms. Please use the MUC protocol instead.
*     Arbitrary stanzas may not be passed between clients.
*     vCard support (XEP-0054) is limited to ‘get’ only.
*     Room creation and management as defined in XEP-0045 is not fully supported.
*     Presence probes are not supported.

## How to connect using Pidgin
http://help.hipchat.com/knowledgebase/articles/64439-how-to-connect-using-pidgin

**Warning**: If you choose to use non-HipChat client you will miss out on some of or best features: file sharing, @mentions, inline previews for images, YouTube videos, Tweets, etc, audio/video chat, and room creation/management. More details here.

Pidgin is a free chat client for Windows and Linux that supports many networks.
## Account setup

1.     Open Pidgin (we require v2.7.0 or above)
2.     Go to the “Add Account” window
3.     Protocol: Select “XMPP”
4.     Username: Enter your username from [this page](https://www.hipchat.com/account/xmpp)
5.     Domain: “chat.hipchat.com”
6.     Resource: “xmpp”
7.     Password: Your HipChat account password
8.     Click “Add”
9.     If prompted to accept certificate, click “Accept” (Tech note: Pidgin on Windows doesn’t ship with DigiCert’s root cert)

You should now see your HipChat contacts appear in your buddylist.
## Joining a room

1.     Go to “Buddies” → “Join a Chat…” or hit Ctrl+C
2.     Select your HipChat account in the dropdown menu at the top
3.     For “Room”, enter an “XMPP/Jabber Name” from [the room list](https://www.hipchat.com/account/xmpp)
4.     For “Server”, enter “conf.hipchat.com”
5.     For “Handle”, enter your “Room nickname” from [this page](https://www.hipchat.com/account/xmpp)
6.     Leave the Password field blank
7.     Click “Join”

Joining rooms using the “Room List” dialog is not supported since it will not send the proper handle (nickname).

Also please note that if your group is using HipChat Server, the XMPP link in number 3 will not work. Instead, use https://your.hipchat.fqdn.com/account/xmpp﻿ ﻿replacing your.hipchat.fqdn with your servers FQDN. For number 4, please use conf.btf.hipchat.com for HC Server instead of conf.hipchat.com.﻿

## Known issues

1.     Pidgin sends up user status and idle times in a way that can be misinterpreted by our system. This can result in you being left as 'away' when returning from idle.

### Troubleshooting

*     ﻿When using Pidgin with HipChat, it requires you to use your real name as your handle when entering a chatroom rather than your username. If you don't do that, it returns a 406: Not Acceptable error.