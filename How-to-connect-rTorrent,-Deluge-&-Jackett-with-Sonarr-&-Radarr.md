Enable Advanced Options in Sonarr/Radarr

rTorrent
```
Host: 127.0.0.1
Port: 443
URL Path: /{username} OR /rutorrent/plugins/httprpc/action.php
Username: {username}
Password: {password}
SSL: On
```

Deluge
```
Host: 127.0.0.1
Port: <web port - found in deluge settings>
URL Path: /deluge
Password: {password}
```

Jackett urls need to be formatted as such:

http://127.0.0.1:9117/jackett/api/v2.0/indexers/tracker/results/torznab/

Note: **http**, not https. Domain.ltd becomes 127.0.0.1 and the addition of the port 9117

The nginx reverse proxy is password protected, so you can't just throw the url at Sonarr. But we can bypass the protection by connection via the localhost:port combination