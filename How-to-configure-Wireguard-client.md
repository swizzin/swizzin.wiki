swizzin supports the Wireguard VPN server/client configuration. There are currently no plans to support OpenVPN at this time.

#### <span style="font-family: helvetica, arial, sans-serif;">Server setup:</span>

On your server, if you haven't already, install the wireguard package with box:

    sudo box install wireguard

This will take just a moment. At the end of the configuration, the installer will print your client configuration. It will look something like this:

    [Interface]
    Address = 10.100.0.2
    PrivateKey = {averysecretkey}
    ListenPort = 21841

    [Peer]
    PublicKey = {apublickey}
    Endpoint = {shared/dedicated IP}:{port}
    AllowedIPs = 0.0.0.0/0

    # This is for if you're behind a NAT and
    # want the connection to be kept alive.
    #PersistentKeepalive = 25

Your interface address, private key, public key, and endpoint will all vary based on your specific user/key. Please do not change any of these values because they will not work otherwise.

#### <span style="font-family: helvetica, arial, sans-serif;">Client install:</span>

If you haven't already installed Wireguard on your local machine, now would be a great time to set that up. You can find installation instructions for many Linux distributions and MacOS at the Wireguard website: [here](https://www.wireguard.com/install/).

Windows clients are not officially supported by the team at this time, but support is coming soon<sup>tm</sup>. However, Ludvig Strigeus, the original author of uTorrent (before it went to shit), has developed an open-source Wireguard client for Windows called [TunSafe](https://tunsafe.com). <span style="color: #ff6600;">While the client itself is open-source and developed by a community member with prior credibility, it bears mentioning that using this client _**completely, 100% at your own risk**_ as it is not developed or maintained by the Wireguard team. You have been warned.</span>

You can find downloads for TunSafe: [here](https://tunsafe.com/download).

#### <span style="font-family: helvetica, arial, sans-serif;">Client setup:</span>

##### <span style="font-family: helvetica, arial, sans-serif;">Linux / MacOS:</span>

Simply copy-paste the configuration file outputted at the end of the server setup into a file in /etc/wireguard.

    sudo nano /etc/wireguard/wg0.conf
    sudo chmod 600 /etc/wireguard/wg0.conf
    sudo wg-quick up wg0

Wireguard should now be up and tunnelling all you traffic through swizzin. [Check your IP Address](https://duckduckgo.com/?q=ip+address&ia=answer). It should now reflect your shared or dedicated IP for your slot.

On Linux systems, you can configure a systemd service to automatically run and enable this configuration on each boot:

    sudo systemctl enable wg-quick@wg0

##### <span style="font-family: helvetica, arial, sans-serif;">TunSafe/Windows:</span>

Copy-paste the contents of the client configuration outputted at the end of configuration into a file onto your local desktop, eg: swizzin.conf.d

Open TunSafe, click and drag the configuration file you just created to the TunSafe window. TunSafe will automatically import the client configuration and connect. Easy!

[Check your IP Address](https://duckduckgo.com/?q=ip+address&ia=answer). It should now reflect your shared or dedicated IP for your slot.

##### <span style="font-family: helvetica, arial, sans-serif;">Android:</span>

On your server, type the following:

    u=$(whoami)
    qrencode -t ansiutf8 < ~/.wireguard/$u.conf

[Download](https://play.google.com/store/apps/details?id=com.wireguard.android&hl=en_US)<span style="color: #626262; background-color: #ffffff;"> the Wireguard Client from the Google Play Store. Open it up and at the bottom right corner, hit the + button and choose "Create from QR code". Use your phone's camera to scan the QR code. Boom! Your android client has just been setup. Enable it by flicking the toggle for your connection on the main menu.</span>