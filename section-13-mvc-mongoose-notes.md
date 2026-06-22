# Section 13: Mastering MVC Architecture with Mongoose

## 1) Introduction to MVC Architecture
- MVC = Model, View, Controller.
- **Model**: data and database logic.
- **View**: UI/output shown to users.
- **Controller**: handles requests and connects Model + View.
- Goal: keep code organized, reusable, and easier to maintain.

## 2) Controllers in Action: Organizing Your Application Logic
- Controllers contain the business/request-handling logic.
- They should be small and focused.
- Controllers receive input, call models/services, and send responses.
- Do not put database or view logic everywhere; keep it centralized.

## 3) Views Explained: Creating and Managing User Interfaces
- Views are the presentation layer.
- They display data received from controllers.
- A view should not contain heavy business logic.
- Keep views simple and focused on displaying output.

## 4) Introduction to Mongoose and Models
- Mongoose is an ODM for MongoDB.
- It provides schemas, models, validation, and query helpers.
- A **model** is the compiled version of a schema.
- Models are used to create, read, update, and delete documents.

## 5) Mongoose Query Buffering: Queries Wait for Database Connection
- Mongoose can buffer queries before the connection is fully ready.
- This means queries are queued instead of failing immediately.
- Useful during app startup, but connection issues should still be handled properly.

## 6) Schema and Types in Mongoose
- A **schema** defines the structure of documents.
- It specifies field names, types, defaults, validators, and options.
- Common types include String, Number, Boolean, Date, Array, ObjectId, and Buffer.

## 7) CRUD Operation Using Mongoose
- **Create**: add a new document.
- **Read**: fetch one or many documents.
- **Update**: change existing document data.
- **Delete**: remove documents.
- Mongoose provides methods like `create()`, `find()`, `findById()`, `updateOne()`, and `deleteOne()`.

## 8) What are Thenable Objects in JavaScript?
- A thenable is any object with a `.then()` method.
- It behaves like a Promise in async code.
- Mongoose queries are thenable, so they can be used with `await`.

## 9) What is a Mongoose Query?
- A Mongoose query is an object representing a database operation.
- It is not executed immediately until awaited or completed.
- Queries can be chained with conditions, sorting, limiting, and other operators.

## 10) What are Documents in Mongoose?
- A document is a single record stored in a MongoDB collection.
- Mongoose documents are instances of models.
- Documents include field data plus Mongoose methods and helpers.

## 11) Integrating Mongoose in Our TodoApp
- Connect the app to MongoDB using Mongoose.
- Define a todo schema and model.
- Use the model in controllers to store and fetch todo data.
- Keep database logic separate from route handling.

## 12) Adding Custom Validation in Mongoose Schema
- Validation ensures data matches required rules before saving.
- You can define required, min, max, match, enum, and custom validators.
- Custom validation is useful for app-specific rules.

## 13) Using Ref and Populate to Fetch Referenced Fields
- `ref` creates a relationship between collections.
- Usually used with `ObjectId` references.
- `populate()` replaces referenced IDs with actual documents.
- Helps when one document needs data from another collection.

## 14) Implementing MVC Architecture in StorageApp
- Split the app into models, controllers, and views.
- Models manage storage-related data.
- Controllers process requests and call model methods.
- Views display responses to the user.

## 15) Integrating Mongoose in UserController
- UserController should handle user-related operations only.
- Use Mongoose models for database actions.
- Validate input before saving or updating user data.
- Keep controller logic clean and focused.

## 16) Integrating Mongoose in FileController
- FileController manages file-related database operations.
- Use models to create, fetch, update, and delete file records.
- Handle errors and return clear responses.

## 17) What are Virtuals in Mongoose?
- Virtuals are computed properties not stored in MongoDB.
- They are useful for derived data like full name from first and last name.
- Virtuals appear when documents are converted to JSON or objects if configured.

## 18) Define Custom Methods on Mongoose Documents
- Document methods are instance methods.
- They work on a single document.
- Use them for behavior tied to one record, like formatting or checking status.

## 19) Define Custom Static Methods on Mongoose Model
- Static methods are called on the model, not on a document.
- Use them for reusable queries or model-level operations.
- Good for logic that applies to the whole collection.

## 20) What Is Middleware in Mongoose?
- Middleware runs before or after certain Mongoose operations.
- It is also called hooks.
- Used for tasks like hashing passwords, logging, or validation.

## 21) Understanding Document Middleware
- Runs on document operations such as `save`, `validate`, `updateOne`, or `deleteOne`.
- Useful when the operation is performed on a specific document instance.

## 22) Understanding Query Middleware
- Runs on query operations like `find`, `findOne`, `updateOne`, and `deleteOne`.
- Useful for filtering, logging, or modifying query behavior.

## 23) Understanding Model Middleware
- Runs on model-level operations.
- Used less often than document or query middleware.
- Helps control behavior for model actions.

## 24) Introduction to Indexes in MongoDB
- Indexes improve query performance.
- They help MongoDB find data faster.
- Useful on frequently searched fields.
- Trade-off: indexes take extra storage and can slow writes slightly.

## 25) Understanding Unique True Property of Mongoose Schema
- `unique: true` tells MongoDB to enforce uniqueness.
- It creates a unique index, not a validator.
- Duplicate values in that field are not allowed.

## 26) Creating Unique Index for Email in Our StorageApp
- Set email field to unique.
- This prevents duplicate user emails.
- Best used for fields that must not repeat.

## 27) Document Versioning in Mongoose
- Mongoose tracks document versions using `__v` by default.
- Versioning helps detect concurrent modifications.
- It is useful for preventing conflicting updates.

## 28) Understanding Mongoose Object
- Mongoose documents are not plain JavaScript objects.
- They contain extra methods, metadata, and helpers.
- Use `toObject()` or `toJSON()` when you need plain data.

## 29) Mongoose Built-in Error Types ValidationError, MongoServerError, etc.
- **ValidationError**: data does not match schema rules.
- **MongoServerError**: database/server-side errors such as duplicate key issues.
- Handle errors carefully to return clear, user-friendly messages.
- Always check error type before deciding the response.
