These plugins are removed during installation because they tend to cause issues by forcing rTorrent to impose speed limits on the user despite the fact that the user may not want these limits to be enforced.

Re-adding them is easy.

```
cd /srv/rutorrent/plugins
svn co https://github.com/novik/rutorrent/trunk/plugins/extratio
chown -R www-data: extratio
systemctl restart php7.0-fpm
```

Simply replace extratio with the plugin of your choice!

There may be a plugin function built into the core at a later date, but until then, this should help get you on your way with missing plugins you might require.