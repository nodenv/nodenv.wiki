When working on multi-user systems, sometimes it's nice to have a global install of node.js for all to use / share.

To install nodenv for usage by all users on the system, this will provide the proper environment variables to be set on login shells. Setting the group ownership allows members of the group to manage nodenv, below creates a new group, you can use a pre-existing one also. To add a user to this group `usermod -aG nodenv user`. Adding a user to this group is not required to use node.js

    git clone https://github.com/nodenv/nodenv.git /usr/local/lib/nodenv
    sudo /usr/sbin/groupadd nodenv
    sudo chgrp -R nodenv /usr/local/lib/nodenv
    sudo chmod g+ws /usr/local/lib/nodenv

Then add the following to `/etc/profile.d/nodenv.sh`

````
export NODENV_ROOT=/usr/local/lib/nodenv
export PATH=$NODENV_ROOT/bin:$PATH

eval "$(nodenv init -)"

# Make sure locally install binaries get priority
export PATH=node_modules/.bin:$PATH
````

Open a new shell to get all the environment variables, then install a few of your favorite plugins

    git clone https://github.com/nodenv/nodenv-update.git "$(nodenv root)"/plugins/nodenv-update
    git clone https://github.com/nodenv/node-build.git $(nodenv root)/plugins/node-build

Install your node.js of choice `nodenv install 4.5.0` and set it to the global default `nodenv global 4.5.0`