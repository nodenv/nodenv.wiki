Frequently Asked Questions:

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