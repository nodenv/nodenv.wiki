See issue [#117](https://github.com/nodenv/nodenv/issues/117) for a previous discussion.

## Create a systemd service for a nodejs app using nodenv

* Example of setup for [Flood](https://github.com/jfurrow/flood): [link](https://github.com/jfurrow/flood/wiki/Install-flood-with-a-service-account#archlinux---nodenv)

**Quick tip**: in general use `ExecStart=/home/user/.nodenv/bin/nodenv exec npm xxx` instead of `ExecStart=npm xxx` (idem for node) and don't forget to set `User=` with the user owning the nodenv installation and `WorkingDirectory=` if nodenv node version was set locally because nodenv is not installed globally.