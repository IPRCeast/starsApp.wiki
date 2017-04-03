# Creating a web API with Mongoose and Expressjs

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
  if (this.isNew) {
    this.createdAt = Date.now();
  }
  this.updatedAt = Date.now();
  next();
});`


# References
[Use docs to create connection string](http://mongoosejs.com/docs/)

