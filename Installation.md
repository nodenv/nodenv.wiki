There are many ways to install nodenv.
The primary installation methods are [documented on the readme](https://github.com/nodenv/nodenv/blob/master/README.md#installation);
but depending on your setup, an alternative method may be preferred.

## Homebrew on macOS (or Linuxbrew on Linux)

https://github.com/nodenv/nodenv#homebrew-on-macos

## Basic GitHub Checkout

https://github.com/nodenv/nodenv/blob/master/README.md#basic-github-checkout

## ZPlug plugin manager for Zsh

Add the following line to your `.zshrc`:

```zplug "RiverGlide/zsh-nodenv", from:gitlab```

Then install the plugin
~~~ zsh
$ source ~/.zshrc
$ zplug install
~~~

The ZPlug plugin will install and initialize `nodenv` and `node-build` and it will add `nodenv` and `nodenv-install` to your `PATH`.

### Upgrading with ZPlug
To update to the latest nodenv and update node-build with newly released Node versions, update the ZPlug plugin:
~~~ sh
$ zplug update RiverGlide/nodenv
~~~