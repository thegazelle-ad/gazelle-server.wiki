# Install

Make sure you have NodeJS and npm installed

[https://nodejs.org/en/download/package-manager/](Install nodejs and npm)

Then install dependencies locally

```
npm install
```

# Run build tool

For single build

```
./node_modules/.bin/webpack
```

Or in watch mode (for active development)

```
./node_modules/.bin/webpack -w
```

Or a production build, (in case you want to deploy)

```
npm run build # runs ./node_modules/.bin/webpack -p --config ./webpack.production.config.js
```

You will find the results in the ./build/ folder (not pushed to git)

Make sure to keep watching the build window, in case there is
a syntax error or something else preventing builds. Your code will not
recompile if there are build errors

# Connect to Ghost and Database
To get Ghost and the database up and running on your server first clone [this repo](https://github.com/thegazelle-ad/database-and-ghost-blog-server) to your computer and follow the readme to get it set up.

When this is done copy database.config.example.js and ghost.config.example.js to their non example counterparts, you would do this as follows in bash:

```
cp database.config.example.js database.config.js
cp ghost.config.example.js ghost.config.js
```

It is important that you name them exactly as specified above.

Now change the config as necessary. The most important is the host and port of your Ghost blog (you can see where it is running in the ghost config.js file in the database-and-ghost repo), and the password and database name of the database being used in database.config.js. In special situations other things might be relevant as well.

When this is done run

`node getGhostConfig.js`

which will fetch the user and password from the database for the Ghost API for you and put it in the ghost.config.js file.

Your repo should now be connected successfully to your local database and Ghost blog.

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
to not restart the server on change, and the frontend code will still
be up to date time. The isomorphism will be broken, but it's not
important for development.

```
node build/server.js
```

Make sure you turn off browser caching. There's an option in Chrome
dev tools to do this.

# Isomorphism

This is served isomorphically. That means the initial render is
on the server, then the identical code is served to the client, and
the web browser client does subsequent renders. If you want to know
more about what isomorphism is, here's an article that might help:

[https://www.lullabot.com/articles/what-is-an-isomorphic-application](What is an isomorphic application?)

# Note on linters

To make sure your linter uses the plugins here, either change the lint command
to run from ./node_modules/.bin/eslint or install all the eslint modules
using npm globally. Like:

```
sudo npm install -g eslint
sudo npm install -g eslint-import-resolver-webpack
... etc (look inside node_modules to see relevant ones)
```