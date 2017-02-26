# Before you start

You need:

1. [nodejs](https://nodejs.org/en/)
1. [npm](https://www.npmjs.com/)
1. [MongoDb](https://www.mongodb.com/)


# How to install

1. Clone this repository.
1. Open a Terminal window and navigate to the repo's directory.
1. Type `cp config.js.development config.js` followed by `Return`.
1. Type `cd import` followed by `Return`.
1. Type `node import-meps-json.js` (on some systems it is `nodejs import-meps-json.js`), followed by `Return`.. This will trigger the import of the database of MEPs. Your Terminal window will display something like this: 
![Importing MEPs data](https://github.com/spaghetti-open-data/tweetyourmep/blob/master/public/screenshots/DB_import.jpg)
1. Note: at the time of writing, the import displays also numerous `Unhandled rejection ReferenceError: doc is not defined`. This is due to a bug in closing Mongoose's default connection. Don't worry and break manually the process by typing `Crtl + C`. You will get a confirmation message `Thanks! You have correctly imported/updated 751 users`.
1. Type `cd ..` followed by `Return`.
1. Start the application by typing n`odejs app.js` followed by `Return`. You will get the message: `Express server listening on port 3000` (the port number may vary).
1. Open a browser window. In the address bar type [http://localhost:3000] (or whatever port number listed by the message in the previous step). You should get the welcome screen.
![Welcome screen](https://github.com/spaghetti-open-data/tweetyourmep/blob/master/public/screenshots/Home_page.jpg)