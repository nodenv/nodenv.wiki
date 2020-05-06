These plugins may be installed with [Homebrew](http://brew.sh) via the [homebrew-nodenv](https://github.com/nodenv/homebrew-nodenv) tap:

* [node-build](https://github.com/nodenv/node-build): **install NodeJS**
* [node-build-update-defs](https://github.com/nodenv/node-build-update-defs): scrape build definitions from nodejs.org and iojs.org
* [nodenv-aliases](https://github.com/nodenv/nodenv-aliases): create aliases for nodenv Node versions
* [nodenv-default-packages](https://github.com/nodenv/nodenv-default-packages): automatically install a list of default packages any time you install a new version with node-build
* [nodenv-each](https://github.com/nodenv/nodenv-each): execute the same command with each installed Node
* [nodenv-npm-migrate](https://github.com/nodenv/nodenv-npm-migrate): migrate global packages from one Node installation to another
* [nodenv-npm-rehash](https://github.com/nodenv/nodenv-npm-rehash): automatically runs nodenv rehash every time you install or uninstall an npm package

    **How**: wraps the `npm` executable and triggers a rehash if the subcommand to npm is `install` or `uninstall`
* [nodenv-package-rehash](https://github.com/nodenv/nodenv-package-rehash): automatically runs nodenv rehash every time you install or uninstall an npm package

    **How**: uses npm's `postinstall`/`postuninstall` lifecycle hooks to rehash whenever a package is installed/uninstalled globally
* [nodenv-package-json-engine](https://github.com/hurrymaplelad/nodenv-package-json-engine): detects node version based on the [engines](https://docs.npmjs.com/files/package.json#engines) field of the current tree's package.json
* [nodenv-nvmrc](https://github.com/ouchxp/nodenv-nvmrc): detects node version based on the .nvmrc file
* [nodenv-update](https://github.com/nodenv/nodenv-update): update nodenv and installed plugins
* [nodenv-vars](https://github.com/nodenv/nodenv-vars): safely sets global and per-project environment variables