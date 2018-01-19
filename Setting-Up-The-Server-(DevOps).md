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

Then setup SSH on the server by first adding an ssh key as [described here](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/), and then [add the key] to the Github account of `gazelle-deployment-bot`.