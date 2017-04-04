# Setup Nodejs and Express Web Server and Connect Mongodb
__These instructions are for Windows

### Prerequisites
1. Download and install nodejs
2. Download and install mongodb

create app directory
 `md meanAppDemo`

change directory to created directory
 `cd meanAppDemo`

Initialize App using NPM (Node Package Manager) to create package.json file
 `npm init`

Install expressjs
 `npm install -g express --save`

create server.js file
 `type NUL > server.js`

Add the following code to the server.js file

 `var express = require('express')
  var path = require('path');
  var app = express()
  app.listen(80, function () {
  console.log('Express app listening on port 80!')})`

 Service index.html by adding the following code

 `app.use(express.static(path.join(__dirname, 'public')));
 app.get('/', function (req, res) {
  res.sendFile(path.join(__dirname, '../public', 'index.html'));
 });`

create directory public
 `md public`

change to public directory
 `cd public`

create index.html file
 `type NUL > index.html`

install mongodb libraries and connection
 `npm install mongoose --save`

Include mongoose library. This includes the mongodb client library.
 `var mongoose = require('mongoose');`

database connection string
 `mongoose.connect('mongodb://localhost/meanStackDB', function (err) {
   if (!err) {
    console.log('Mongodb connected');
   } else if (err) {
    console.log('Mongo failed to connect', err);
   }
  });`

# References
* Setup Nodejs and Expressjs: [https://expressjs.com/en/starter/installing.html](https://expressjs.com/en/starter/installing.html)

* Complete 'hello world' example: [https://expressjs.com/en/starter/hello-world.html]

* Serving Static Files: [https://expressjs.com/en/starter/static-files.html]