# Install

Make sure you have NodeJS and npm installed

[Install nodejs and npm via nvm](https://github.com/creationix/nvm)

For this, the main, repo we use node v9.3.0 and npm 5.6.0 (it's important not to use npm 5.5.x which may come as the default with node v9.3.0 as npm 5.5.x has a bug that breaks on node 9.3.0). Use any other versions at your own peril.

Then install dependencies locally

```
npm install
```

# Connect to Ghost and Database
To get Ghost and the database up and running on your server first clone [this repo](https://github.com/thegazelle-ad/database-and-ghost-blog-server) to your computer and follow the readme to get it set up.

When this is done copy database.config.example.js and ghost.config.example.js (They are both in the config folder) to their non example counterparts, you would do this as follows in bash:

```
cp config/database.config.example.js config/database.config.js
cp config/ghost.config.example.js config/ghost.config.js
```

It is important that you name them exactly as specified above.

Now change the config as necessary. The most important is the host and port of your Ghost blog (you can see where it is running in the ghost config.js file in the database-and-ghost repo), and the password and database name of the database being used in database.config.js. In special situations other things might be relevant as well.

When this is done run

`./scripts/get-ghost-config.sh`

which will fetch the user and password from the database for the Ghost API for you and put it in the ghost.config.js file.

Your repo should now be connected successfully to your local database and Ghost blog.

# Connect to Amazon S3

Very similarly you need to setup a config file. Start off by running

`cp config/s3.config.example.js config/s3.config.js`

if you are simply running for development this is all you'll need to do as the code won't actually request the S3 server without being in beta or production mode. If you are setting up for production though you will need to generate a new (if you don't have an old one saved) pair of access keys which you do by going to your Amazon AWS account > My Security Credentials > Access Keys (Access Key ID and Secret Access Key) > Generate new key. And then you simply fill out the config file as is clearly outlined by the object.

# Run build tool

For single build

```
npm run build
```

Or in watch mode (for active development)

```
npm run build:watch # or npm run build -- -w
```

Or a beta build, (in case you want to deploy beta)

```
npm run build:staging
```

Or a production build, (in case you want to deploy production)

```
npm run build:production
```

You will find the results in the `./build/` and `./static/build/` folders (not pushed to git)

Make sure to keep watching the build window, in case there is
a syntax error or something else preventing builds. Your code will not
recompile if there are build errors

# Run Ghost Blog

Remember to run your Ghost blog before running the server so you can access the article data by running:
```
nvm use 4.2
npm start --production
```
in the database-and-ghost repository.

# Run server

You need to re-run the server to isomorphically serve the latest
version. However, if you are just changing frontend, you can choose
to not restart the server on change, and just refresh the page, and the frontend code will still
be up to date time. The isomorphism will be broken, but it's not
important for development.

```
npm start # or node build/server.js
```

If you are not restarting the server you may have to disable caching for refresh to work. There's an option in Chrome
dev tools to do this.

# Backing up database

(This is only needed for production, not for development)

To backup the database, a script has been written that will automatically dump the database and upload it to the "Timestamped Ghost Dumps" folder in the [Gazelle Engineering Google Drive](https://drive.google.com/drive/u/1/folders/0B5ceCeOuBd1tVWNSX2k2RVUtOFk). To set it up, first copy the example script to it's new file. Again names are important when copying.

`cp scripts/backupDatabase.example.sh scripts/backupDatabase.sh`

Now type

`which node`

in your terminal, copy the output, and as written at the top of the backupDatabase.sh script fill it in as the nodePath variable. We do this for using Cron to regularly update it, and Cron can't access environment variables (like just writing the command node, it needs a path, and since you might be using nvm, might be using some other way of installing node, that path can be very different from computer to computer).
Also fill in the name of the database you want to dump from in the databaseName variable.

Now run

`./scripts/getGoogleApiOAuthToken.sh`

and follow the instructions to get and store an OAuth token on your computer. It will be stored in ~/.credentials. You should now be ready to backup the database. First check that it runs correctly by running

`./scripts/backupDatabase.sh`

(if you want logs uncomment the print statements in the backupDatabase.sh and scripts/helperFiles/uploadDatabaseDump.js files) and if everything works you should now be able to setup Cron to regularly update the database automatically.

To setup Cron run

`crontab -e`

and open it in your favourite editor.
Below all the comments you can now add in the line

`0 2 * * Thu /path/to/gazelle-front-end/scripts/backupDatabase.sh`

And Cron should be setup to update your database every Thursday morning at 2 AM. Remember to check it actually does this. You can also test it by temporarily setting the time fields to `* * * * *` to have it backup once a minute for temporary testing.
And remember to change the `/path/to` to your actual path to the repository.

# Isomorphism

This is served isomorphically. That means the initial render is
on the server, then the identical code is served to the client, and
the web browser client does subsequent renders. If you want to know
more about what isomorphism is, here's an article that might help:

[What is an isomorphic application?](https://www.lullabot.com/articles/what-is-an-isomorphic-application)

# Note on linters

Linting is included in webpack, so when building your code while developing check the linting errors to make sure you're following the recommended coding style