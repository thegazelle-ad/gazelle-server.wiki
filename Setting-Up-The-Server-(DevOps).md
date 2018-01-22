Firstly, just to reiterate, this is the guide to setup The Gazelle's server for production, you only need this if you are handling the main DevOps for The Gazelle, this is not related to normal development.

# Creating the server
At the time of writing we are using Digital Ocean. To setup a new Droplet you can follow [this guide](https://www.digitalocean.com/community/tutorials/how-to-create-your-first-digitalocean-droplet#step-10-%E2%80%94-logging-in-to-the-droplet). We are currently using one of the Ubuntu 16.04 "Flexible Droplets" with 2GB RAM and 2 vCPUs located in London.

# Initial Server Setup
Here is [a really good guide](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04) for setting up an Ubuntu 16.04 server initially (which is what we use), this is the recommended guide to follow regardless of whether the current provider is Digital Ocean or not.

# Setting up git and connecting to Github
We use a "Machine User" as [described here](https://developer.github.com/v3/guides/managing-deploy-keys/#machine-users) with the username `gazelle-deployment-bot`. The login credentials can be found on the `nerds@thegazelle.org` LastPass account (which the lead engineers have access to). The `gazelle-deployment-bot` is an outside collaborator to the `thegazelle-ad` organization with read-only access to the repos it needs to use. Remember to add it as an outside collaborator to any new repos which may be needed, but only read-only as code should never be edited from the server (see [this guide](https://help.github.com/articles/adding-outside-collaborators-to-repositories-in-your-organization/)).

First setup git

```
git config --global user.name "Gazelle Deployment Bot"
git config --global user.email nerds@thegazelle.org
# This one is just personal preference
git config --global core.editor vim
```

Then setup SSH on the server by first adding an ssh key as [described here](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/), and then [add the key](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) to the Github account of `gazelle-deployment-bot`.

# Install necessary programs
First [install nvm](https://github.com/creationix/nvm) and install the needed versions of node and npm (order is important as we want forever and npm v5.6.0 paired with node v9.3.0)

```
nvm install 9.3.0
npm install -g npm@5.6.0
npm install -g forever
nvm install 4.2
```

You will also need python2 for some of the npm packages to run and it doesn't ship with Ubuntu 16.0.4, you can probably install it in many ways but [here](https://askubuntu.com/a/831075) is a simple guide which basically consists of

```
sudo apt install python2.7
sudo apt install python-pip
sudo apt install pip3
```

# Install the server
You just follow [the wiki page for setting up the server](https://github.com/thegazelle-ad/gazelle-server/wiki/Setting-Up), and remember to do the parts only needed for production as well. Remember to install the `stable` branch for production and `master` for staging. We normally name the main server directory `server` and the ghost + database one `ghost`.

