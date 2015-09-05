Register your bot user with [NickServ](https://freenode.net/faq.shtml#userregistration)

    [
      {
        "nickname": "IRC-BOT-NAME",
        "server": "irc.freenode.org",
        "token":"BOT-TOKEN-FROM-SLACK",
        "channelMapping": {
          "#archlinux-irc": "#archlinux", //some channels to connect
            "#angular-irc": "#angularjs"  //leftone is slack rightone irc
        },
            "ircOptions": { //HERE are options for connecting to irc.
          "floodProtection": false,
          "floodProtectionDelay": 1000,
            "userName": "IRC-BOT-NAME",
            "password": "foobar",
            "debug": true
        }
      }
    ]