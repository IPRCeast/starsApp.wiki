# Basic Frontend with Angularjs

## Prerequisite
Github must be installed. You can download it from [https://git-scm.com/downloads](https://git-scm.com/downloads)

Change directory to public
`cd public`

install Bower
`npm install bower -g`

Initialize Bower
`bower init` 

Install Angular, bootstrap and fontawesome libraries using bower package manager.

            `bower install angular --save`
            `bower install bootstrap --save`
            `bower install fontawesome --save`

Complete index.html.

 `<!doctype html>`
    `<html>`

    `<head>`
        `<meta charset="utf-8">`
        `<title></title>`
        `<meta name="Mean Stack Demo App" content="">`
        `<meta name="viewport" content="width=device-width">`

        `<!-- bootstrap css -->`
        `<link rel="stylesheet" href=" bower_components/bootstrap/dist/css/bootstrap.css" /> -->`

        `<!-- icons -->`
        `<link rel="stylesheet" href="bower_components/font-awesome/css/font-awesome.min.css" type="text/css">`

        `<!-- js libraries -->`
        `<script src="bower_components/angular/angular.min.js"></script>`
        `<script src="bower_components/angular-messages/angular-messages.js"></script>`
        `<script src="bower_components/angular-ui-router/release/angular-ui-router.min.js"></script>`
        `<script src="bower_components/angular-bootstrap/ui-bootstrap-tpls.min.js"></script>`

        `<!-- Application scripts -->`
        `<script src="scripts/app.js"></script>`
        `<script src="scripts/controllers/main.js"></script>`
    `</head>`

    `<body>`
        `<div ng-app="meanDemoApp">`
            `<div ui-view></div>`
        `</div>`
    `</body>`

    `</html>`

Create app.js (the main angular app)



# References

### Introduction to Angular (Microsoft Virtual Academy) Watch Video: https://www.youtube.com/watch?v=X2y3LsatpQo
### Learn about Bower Package Manager @ https://bower.io/