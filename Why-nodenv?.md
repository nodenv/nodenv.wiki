# Why choose nodenv?

Because nodenv was forked from rbenv, many of the reasons to choose nodenv over others are similar to why one would [choose rbenv over rvm](https://github.com/rbenv/rbenv/wiki/Why-rbenv%3F). (Nodenv also inherits a much longer battle-tested history than others.)

## Auto switching

One of the biggest reasons to choose nodenv over the others is that nodenv can automatically select the appropriate node version for a given project.
Neither nvm nor n have auto-switching capabilities out of the box.
They both require some form of 'use' command to activate a given version; which lasts for the lifetime of the shell (or until another version is activated).

## Architecture

To gain auto-switching capability, one must use avn in conjunction with either nvm, n or nodebrew.
However, avn requires overriding the builtin shell commands `cd`, `pushd` and `popd`; which can be considered dangerous and error prone.
(ie, what happens if a user has their own cd-wrapping functions, or perhaps a cd alias, etc)

Nodenv accomplishes its auto switching by inserting a directory of shims into `$PATH`.
This means nodenv does not need to have anything loaded into the shell itself; nor rely on overriding shell commands.
(This also has the side effect of not having any performance impact on commands that don't involve running node itself;
as opposed to nvm's need to be loaded into the shell, or avn's need to run code _every time you change directories_.
https://www.google.com/search?q=nvm+slow+startup)

## Shell support

nodenv supports bash, fish and zsh.
nvm does not support Fish, nor does it work reliably on FreeBSD

## Custom configurations

A special note in contrast to `n`;
nodenv does not alter or modify the installed node_modules (or the node bin itself) when switching between them. 
`n` on the other hand, shares a single global node_modules, which may need recompiled between nodes.
`n` also [resets npm to the stock version](https://github.com/tj/n/issues/210) each time you switch node versions.
This means if you install the latest version of npm in a node version, when you switch to a different node version and back you will no longer be on the latest npm.

With nodenv, it is trivial to have multiple versions of the same node release, each with different versions of npm. 
Or even to have multiple nodes with different compile-time flags, all for the same node release.

## CLI consistency

Owing to its heritage, nodenv has the exact same command interface as rbenv itself (and other rbenv derivatives, like pyenv or jenv).
This is particularly helpful for developers who work in both node and ruby or python (or other), as you have an identical set of commands for version switching across multiple languages. 

Even more than just CLI commands themselves, the _semantics_ of those commands and how the *env tools behave are the same. 
This is tremendously helpful when debugging, for if you know one *env tool, you know them all.