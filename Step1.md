# Setup Nodejs and Express Web Server and Connect Mongodb
These instructions are for Windows

### Prerequisites
1. Download and install nodejs
2. Download and install mongodb

Create folder data folder
 `cd\` 
`md data`

Create app directory
 `md meanAppDemo`

Change directory to meanAppDemo
 `cd meanAppDemo`

Initialize App using NPM (Node Package Manager) to create package.json file
 `npm init`

Install expressjs
 `npm install express --save`
 `npm install mongooose --save`
 `npm install body-parser --save`

Create server.js file
 `type NUL > server.js`

Add the following code to the server.js file

 `var express = require('express')
  var path = require('path');
  var app = express()
  var bodyParser = require('body-parser');
  app.use(bodyParser.urlencoded({ extended: true }));
  app.use(bodyParser.json());
  app.listen(80, function () {
  console.log('Express app listening on port 80!')})
  Service index.html by adding the following code
  app.use(express.static(path.join(__dirname, 'public')));
  app.get('/', function (req, res) {
  res.sendFile(path.join(__dirname, '../public', 'index.html'));
  });`

Create directory public
 `md public`

Change to public directory
 `cd public`

Create index.html file
 `type NUL > index.html`

Install mongodb libraries and connection
 `npm install mongoose --save`

Include mongoose library. This includes the mongodb client library.

  `var mongoose = require('mongoose');`

Database connection string
 
 `mongoose.connect('mongodb://localhost/meanStackDB', function (err) {
   if (!err) {
    console.log('Mongodb connected');
   } else if (err) {
    console.log('Mongo failed to connect', err);
   }
  });`

# References
* Installing Nodejs and Expressjs: [https://expressjs.com/en/starter/installing.html](https://expressjs.com/en/starter/installing.html)

* Express 'Hello World' example: [https://expressjs.com/en/starter/hello-world.html]

* Serving Static Files: [https://expressjs.com/en/starter/static-files.html]