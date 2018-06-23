### So you've installed PLEX but cannot see your new server when opening the PLEX web app?

Here is a quick guide on how to fix this.

### 1. The Tunnel

First we need to setup the tunnel. This has different steps depending on your OS

##### Windows

1. We need to open an SSH tool like [KiTTY](https://www.fosshub.com/KiTTY.html/kitty.exe) as used when you first installed swizzin.
2. Once you have added your connection information, look at the left menubar.
Go into: Connection - SSH - Tunnels
3. Here you need to set `Source Port: 8888` and `Destination: localhost:32400`.
4. Press the “Add” button.
5. Go to the top of the left menubar and click `Sessions` and then save your profile.
6. Now SSH into your server.


##### Linux/OS X

Open a terminal a and issue the command (change username and IP): 
        `ssh username@yourIPorHost.com -L 8888:localhost:32400`

### 2. Claim Plex

Now that the tunnel is setup, open your web browser and type in `localhost:8888/web`.

Now open 
This should load the PLEX webapp and guide you through the creation of the new PLEX server.

I hope this has helped you gain access to your new PLEX server.

Please keep in mind, that this guide was written a approximately 2am.
Feel free to edit and contribute to this guide, if any errors is found or optimization can be done.

Thank you.

/Vach0n