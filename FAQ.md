# available node versions are out of date

nodenv (being forked from rbenv) uses node-build to install new versions of node. node-build (being forked from ruby-build) bundles the build definition files for the versions of node it can install (for reasons). This means you need to keep node-build up to date to install recent versions of node. (At least until [nodenv/node-build#145](https://github.com/nodenv/node-build/issues/145) is completed.) Accordingly, how you update node-build depends on how it was installed:

- homebrew: `brew update && brew upgrade nodenv node-build`
- git: `git pull origin master` (or appropriate remote name)

Other options:
- use the [nodenv-update](https://github.com/nodenv/nodenv-update) plugin: `nodenv update`
- scrape your own build definitions with [node-build-update-defs plugin](https://github.com/nodenv/node-build-update-defs): `nodenv update-version-defs`



# node is not available

- `"The program 'node' is currently not installed"`
- `"node: command not found"`

This indicates that either nodenv isn't running or the shims aren't in `PATH`. Per https://github.com/nodenv/nodenv#installation there are 2 essential steps:
1. nodenv itself must be in `PATH`
2. nodenv's shims must be in `PATH`

#2 can be done for you automatically by adding `eval "$(nodenv init -)"` to your `~/.bashrc` as instructed by the output of `nodenv init`

# cannot remove shim

nodenv keeps shims around in two cases:

- The executable is still present in _any_ Node version. Check with `nodenv whence <shim>`
- The shim was kept around by a plugin. Check your list of plugins: `nodenv hooks rehash`

Typically this is as easy as `ls -al $(nodenv root)/versions/*/bin` and you'll find the offending bin still lives in one of your node versions. Remove it and then `nodenv rehash`.