Setting up transdroid for swizzin is easy!

### rTorrent

##### Basic Settings

Server type: rTorrent

IP or hostname: your ip or host

username: your username

password: your user's password

##### Advanced Settings

scgi mount point: /rutorrent/plugins/httprpc/action.php OR /{username} (the httprpc plugin is much lighter on data, which might be of concern to you on mobile data)

ssl: yes

Accept all SSL certificates: yes (if you have a valid certificate with let's encrypt or other, this box is optional)

### Deluge

##### Basic Settings

Server type: Deluge 1.2+

IP or hostname: your ip or host

username: your username

password: your password

Deluge web password: your password again

##### Advanced Settings

Port number: 443

Folder: /deluge

ssl: on

Accept all SSL certificates: yes (if you have a valid certificate with let's encrypt or other, this box is optional)