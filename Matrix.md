At config you will see
``` yaml
matrix:
  enabled: false
  homeserver: "" 
  accessToken: ""
  roomId: ""
```

## Homeserver
your Matrix server ip like matrix.org
## Access Token
you can get it like this: 

1. Go to "Help & About" tab
2. Scroll to the bottom and click on <click to reveal> to get it!
3. paste to config

or this:
``` shell
curl -XPOST \
  -d '{"type":"m.login.password", "user":"<userid>", "password":"<password>"}' \
  "https://example.com:8448/_matrix/client/r0/login"
```

## Room ID
it looks like this
```
!<ROOMID>:<SERVER>
```

> P.S - i dont use matrix cuz i do own messenger and dont use it.

### Done!