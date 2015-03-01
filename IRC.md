# Getting Started
[Freenode Setup Doc](https://freenode.net/faq.shtml#nicksetup)

* install IRC client -  [LimeChat](http://limechat.net/mac/)
* connect to freenode as the server
* pick the username you want when you log in
* once you are logged in with the username you want then execute the following on the LimeChat prompt:

```irc
/msg NickServ REGISTER put_your_password_here youremail@example.com
```

* You will receive an email with more instructions

## Login

```irc
/msg NickServ IDENTIFY foo password
```

## SASL

Secure Auth - it's in the Server settings in LimeChat

## Additional Nicks

Create a new nick and switch to it with `/nick myNewNickName` and once running as the new nick, add it to your account with the `/msg NickServ GROUP` command.

```irc
/nick myNewNickName
/msg NickServ GROUP
```

## My Nick
Prevent others from using your nick. 

```irc
/msg NickServ SET ENFORCE ON
```

# LimeChat
[LimeChat](http://limechat.net/mac/) works great. 

```bash
$ brew cask install limechat
```