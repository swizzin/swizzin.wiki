`box` is the main tool to manage your server, it is the heart nearly all the commands you can give swizzin.

# Usage:

```
box [ install | remove | upgrade ] pkg1 pkg2 [...]

box [ adduser | deluser | chpasswd ] username

box [ list | update ]

box panel fix-disk [ root | home ]

box
```

#### `box install`
The install function requires at least one package name as an argument but will accept multiples.

Example: `box install quassel syncthing znc`


#### `box remove`               
The remove function requires at least one package name as an argument but will accept multiples.

Example: `box remove quassel syncthing znc`

#### `box adduser`
The adduser function requires a single user to be specified, this user will be created.

Example: `box adduser freeloadingfriend`

#### `box deluser`
The deluser function requires a single user to be specified, this user will be removed.

Example: `box deluser exgirlfriend`

#### `box chpasswd`
The chpasswd function requires a single user to be specified, their password will be changed.

Example: `box chpasswd forgetfulfriend`

#### `box update`
The update command will update your local swizzin repository to the latest version and run important update scripts 

#### `box upgrade`
Runs the associated upgrade script. Currently:
* deluge - for recompiling
* flood - for recompiling
* nginx - updates swizzin nginx configs with any changes
* ombi - for version bumps
* plex - Mr. Worf's updateplex script to automatically keep Plex up to date
* rtorrent - for recompiling
* rutorrent - re-run's the ruTorrent nginx script

#### `box panel fix-disk`
The panel fix-disk command change the disk widget in the web panel to root or home.

#### `box list`
The list command will list packages available to be managed by box.

#### `box rtx`
To starts the r(u)Torrent extras management interface (rtx alone will also do)
 