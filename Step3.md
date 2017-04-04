# StepThree: Form Creation, Submit and View

Add the following code to main.html

    `<nav class="navbar navbar-default">`
        `<div class="container-fluid">`
            `<div class="navbar-header">`
            `<a class="navbar-brand" href="/">`
            `Mean Demo App`
            `</a>`
            `</div>`
        `</div>`
        `</nav>`
        `<div class="container">`
        `<div class="page-header">`
        `<h2>Input form <small>send to backend</small></h2>`
        `</div>`
        `<form class="form-inline" ng-submit="save(firstname, lastname)">`
        `<div class="form-group">`
            `<label for="exampleInputFirstName">First Name</label>`
            `<input type="text" class="form-control" ng-model="lastname" id="exampleInputFirstName" placeholder="Jane">`
        `</div>`
        `<div class="form-group">`
            `<label for="exampleInputLastName">Last Name</label>`
            `<input type="text" class="form-control" ng-model="firstname" id="exampleInputLastName" placeholder="Doe">`
        `</div>`
        `<button type="submit" class="btn btn-default">Save</button>`
        `</form>`


        `<div class="page-header">`
        `<h2>Users <small>Saved data from backend.</small></h2>`
        `</div>`
        `<div class="table-responsive">`
            `<table class="table">`
                `<thead>`
                    `<tr>`
                        `<th>Firstname</th>`
                        `<th>Lastname</th>`
                        `<th>Date Created</th>`
                    `</tr>`
                `</thead>`
                `<tbody>`
                    `<tr ng-repeat="application in applications">`
                        `<td>{{application.firstname}}</td>`
                        `<td>{{application.lastname | uppercase}}</td>`
                        `<td>{{application.createdAt | date }}</td>`
                    `</tr>`
                `</tbody>`
            `</table>`
        `</div>`
        `</div>`




#References
## Bootstrap Forms getbootstrap.com
## Form Validation: Review documentation on Angular form validation [W3 School Angular Form Validation](https://www.w3schools.com/angular/angular_validation.asp)
## Angular Data Binding: Review documentation on Angular data binding to input elements [W3 School Angular Forms](https://www.w3schools.com/angular/angular_forms.asp)
## Angular Messages (for alerting) [ngMessages](https://docs.angularjs.org/api/ngMessages/directive/ngMessages)
