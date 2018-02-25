Firstly, just to reiterate, this is the guide to setup The Gazelle's server for production, you only need this if you are handling the main DevOps for The Gazelle, this is not related to normal development.

# Creating the server
At the time of writing we are using Digital Ocean. To setup a new Droplet you can follow [this guide](https://www.digitalocean.com/community/tutorials/how-to-create-your-first-digitalocean-droplet#step-10-%E2%80%94-logging-in-to-the-droplet). We are currently using one of the Ubuntu 16.04 "Flexible Droplets" with 2GB RAM and 2 vCPUs located in London.

# Initial Server Setup
Here is [a really good guide](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04) for setting up an Ubuntu 16.04 server initially (which is what we use), this is the recommended guide to follow regardless of whether the current provider is Digital Ocean or not.

# Setting up git and connecting to Github
We use a Github "Machine User" as [described here](https://developer.github.com/v3/guides/managing-deploy-keys/#machine-users) with the username `gazelle-deployment-bot`. The login credentials can be found on the `nerds@thegazelle.org` LastPass account (which the lead engineers have access to). The `gazelle-deployment-bot` is an outside collaborator to the `thegazelle-ad` organization with read-only access to the repos it needs to use. Remember to add it as an outside collaborator to any new repos which may be needed, but only read-only as code should never be edited from the server (see [this guide](https://help.github.com/articles/adding-outside-collaborators-to-repositories-in-your-organization/)).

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

> Note: Since you install `9.3.0` first, this will become the nvm default on startup (which is intended), but since you install `4.2` last that will be your active version, therefore, if you're doing all this in one go, remember to run `nvm use 9.3.0` (or `nvm use default` should be equivalent if installed correctly) before installing the main repo where this version is our officially supported one.

You will also need python2 for some of the npm packages to run and it doesn't ship with Ubuntu 16.0.4, you can probably install it in many ways but [here](https://askubuntu.com/a/831075) is a simple guide which basically consists of

```
sudo apt install python2.7
sudo apt install python-pip
sudo apt install pip3
```

# Reconfigure timezone
We run the server on UAE time, the easiest way to reconfigure the timezone is running

```
sudo dpkg-reconfigure tzdata
```

Which will take you through an interactive guide so you can set the timezone to `Asia/Dubai` (or Abu Dhabi, but I only found Dubai)

# Install the server

## Setting up simple dev environment
You just follow [the wiki page for setting up the server](https://github.com/thegazelle-ad/gazelle-server/wiki/Setting-Up-Dev-Environment) up until but not including the build step. Remember to install the `stable` branch for production and `master` for staging. We normally name the main server directory `server` and the ghost + database one `ghost`.

> NOTE: Remember to set the config of the Ghost blog so that the port is 8003 (or to match the Caddy config whatever that is at the moment), and to do this both in `server/config/ghost.config.js` and in `ghost/config.js`

## Production specific config/setup

### Amazon S3

In the dev setup you copied the dummy S3 config file `config/s3.config.js`, when setting up for production we also need actual credentials in that file. If you're simply migrating the server you can just copy the `s3.config.js` file from that server. If you're starting from scratch you'll need to generate a new pair of access keys which you do by going to your Amazon AWS account > My Security Credentials > Access Keys (Access Key ID and Secret Access Key) > Generate new key. And then you simply fill out the config file as is clearly outlined by the object.

### Generating static http error code pages
In order to not check in a lot of duplicate html pages we have written a short python generator that takes a template and creates specific error pages for each of the 5xx error codes. Generate these pages by simply running `python3 http-error-static-pages/5xx-static-html-generator.py` at the root of the `server` directory.

### Build the source
Now depending on whether you are setting up the staging or production server simply run

```
npm run build:staging
```

or 

```
npm run build:production
```

in the root of the `server` directory.

# Update DNS
We use Cloudflare as our DNS provider. The lead engineers should have access to the login for it. Simply go here and update the IPs so they match the correct IPs for the production/staging server.

# Setup automatic database backups

To backup the database, a script has been written that will automatically dump the database and upload it to the "Timestamped Ghost Dumps" folder in the [Gazelle Engineering Google Drive](https://drive.google.com/drive/u/1/folders/0B5ceCeOuBd1tVWNSX2k2RVUtOFk). To set it up, first copy the example script to it's new file. Names are important when copying.

`cp scripts/backupDatabase.example.sh scripts/backupDatabase.sh`

Now type

`which node`

in your terminal, copy the output, and as written at the top of the backupDatabase.sh script fill it in as the nodePath variable. We do this for using Cron to regularly update it, and Cron can't access environment variables and therefore not the `$PATH` variable either (and since you might be using nvm, might be using some other way of installing node, that path can be very different from computer to computer).
Also fill in the name of the database you want to dump from in the databaseName variable, and the login credentials for MariaDB.

Now run

`./scripts/getGoogleApiOAuthToken.sh`

and follow the instructions to get and store an OAuth token on your computer. It will be stored in ~/.credentials. You should now be ready to backup the database. First check that it runs correctly by running

`./scripts/backupDatabase.sh`

(if you want logs uncomment the print statements in the backupDatabase.sh and scripts/helperFiles/uploadDatabaseDump.js files) and if everything works you should now be able to setup Cron to regularly update the database automatically.

To setup Cron run

`crontab -e`

and open it in your favourite editor.
Below all the comments you can now add in the line

`0 2 * * Thu /path/to/server/scripts/backupDatabase.sh`

And Cron should be setup to update your database every Thursday morning at 2 AM. Remember to check it actually does this. You can also test it by temporarily setting the time fields to `* * * * *` to have it backup once a minute for temporary testing.
And remember to change the `/path/to/server` to your actual path to the repository.

# Setup slack deployment bot
All you should have to do is clone [this repo](https://github.com/thegazelle-ad/slack-deployment-bot) into the home directory of your server and follow the README.

# Setup Swap Space

It is a good idea to setup swap space so that in case a huge load comes in (or we are deploying and therefore building source, Webpack takes up a lot of RAM!) our processes don't simply get killed. [this Digital Ocean guide](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04) details how to setup swap space. In our current setup on the production server we have bought a 2GB volume (very cheaply) so as to be nice to Digital Ocean and not setup swap space on the SSD and setup a 1.5GB swap file there. As the guide recommends we also changes the `swappiness` to 10 and the `vfs_cache_pressure` to 50.

# Setup deployment resources

Clone [this repo](https://github.com/thegazelle-ad/deployment-resources) to the root directory of your server and follow the instructions in the README.

# Run everything
First remember to clone the [deployment-resources repo](https://github.com/thegazelle-ad/deployment-resources).

Now we first append

```
# Replace ENVIRONMENT with "staging" if it's the staging server or "production" for the production server
export GAZELLE_ENV=ENVIRONMENT
```

to the `.bashrc` file of the server. This will tell Caddy and other scripts in `deployment-resources` how to run. Before you follow the rest of these directions you should restart your bash session (exit and re-ssh into the server for example) in order for the changes to take effect.

First we start the main server:

```
cd ~/server
forever start --uid "server" build/server.js
```

Now startup a GNU Screen session (you can find a cheat sheet [here](http://neophob.com/2007/04/gnu-screen-cheat-sheet/), and several tutorials online). We recommend naming the session by for example running `screen -S main`. We also usually use the following `.screenrc` which you are welcome to setup

```
startup_message off
term screen-256color
hardstatus off
escape ^Ff
hardstatus alwayslastline
hardstatus string '%{= kG}[ %{G}%H %{g}][%= %{= kw}%?%-Lw%?%{r}(%{W}%n*%f%t%?(%u)%?%{r})%{w}%?%+Lw%?%?%= %{g}][%{B} %m-%d %{W} %c %{g}]'
vbell off
```

Note that if you use the above `.screenrc` the escape key will be `CTRL + f` instead of `CTRL + a`.

Now in the first window start Ghost:

```
cd ~/ghost
nvm use 4.2
npm start --production
```

Then open another window in the same screen session (`CTRL + f, c`) and start caddy

```
cd ~/deployment-resources
./scripts/run_caddy.sh
```

And then you can detach from the screen session (`CTRL + f, d`), to ever reattach to it (if you named it main) simply execute `screen -r main`.

# Connect to the CI
In order to let CircleCI know the IP/user etc. of your servers we need to set some environment variables. These are described as follows:

- `GAZELLE_SERVER_STAGING_USER`: The user we created for the staging Ubuntu server
- `GAZELLE_SERVER_STAGING_IP`: The IP for the staging Ubuntu server
- `GAZELLE_SERVER_PRODUCTION_USER`: The user we created for the production Ubuntu server
- `GAZELLE_SERVER_PRODUCTION_IP`: The IP for the production Ubuntu server

Also remember to add the CI ssh public key to the `.ssh/authorized_keys` file on the server to allow CircleCI to access it

# Done!
Congratulations! The server should now be setup and running on the relevant domain names, and all dev support such as CI and Slack integration should be working as well! Hope you don't have any stupid bugs to hunt down, and if you do please update this document to help future server admins.