# Creating a web API with Mongoose and Expressjs

Add the following code to the server.js file

Create mongoose schema

              `Schema = mongoose.Schema;
               var ApplicationFormSchema = new Schema({
               firstname: String,
               lastname: String,
               email: String,
               nationality: String,
               createdAt: Date,
               updatedAt: Date });
              // keep track of application creation and updates
              ApplicationFormSchema.pre('save', function (next, done) {
              if (this.isNew) {this.createdAt = Date.now();}
              this.updatedAt = Date.now();
              next();
              });
   mongoose.model('ApplicationFormData', ApplicationFormSchema);`

Assign variable to model
`StudentApplication = mongoose.model('ApplicationFormData');`

Mongoose SCRUD

Search for one application

`app.get('/application/:applicationId', function (req, res) {
   StudentApplication.findOne({_id:req.params.applicationId}).exec(function (err, application) {
    if (err) return res.json(500, err);
    res.json(application);
  });
});`

Find all Applications
`app.get('/applications', function (req, res) {
  StudentApplication.find().sort('-createdAt').exec(function (err, applications) {
    if (err) return res.json(500, err);
    res.json(applications);
  });
});`

Create an Application
`app.post('/applications', function (req, res) {
  console.log(req.body);
  var application = StudentApplication(req.body);
  application.save(function (err) {
    if (err) return res.json(500, err);
    res.json(application);
  });
});
`

Update Application
`app.put('/applications/:applicationId', function (req, res) {
  StudentApplication.update({_id: req.params.applicationId}, req.body, { }, function (err, updatedApplications) {
    if (err) return res.json(500, err);
    res.json(updatedApplications);
  });
});`
 
Delete an Application
`app.delete('/applications/:applicationId', function (req, res) {
  StudentApplication.remove({_id: req.params.applicationId }).then(function (response) {
    if (response.result.n > 0) {
      return res.send({
        success: 'success',
      })
    } else {
      return res.send({
        success: 'no records found',
      });
    }
  })
});`


# References
[Use docs to create connection string](http://mongoosejs.com/docs/)

