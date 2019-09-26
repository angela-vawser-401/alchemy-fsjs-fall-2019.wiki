# **MONGOOSE MIDDLEWARE QUICK SHEET**
**Middleware** (Pre/Post _Hooks_) - Functions which are passed control during execution of asynchronous functions
### **Document Middleware Functions**
* validate
* save
* remove
* init (note: init hooks are synchronous)
### **Model Middleware Function**
* insertMany
### **Aggregate Middleware**
* aggregate
### **Query Middleware Functions**
* count
* deleteMany
* deleteOne
* find
* findOne
* findOneAndDelete
* findOneAndRemove
* findOneAndUpdate
* remove
* update
* updateOne
* updateMany
### **Middleware Use Cases**
* atomizing model logic
* complex validation
* removing dependent documents
* asynchronous defaults
* asynchronous tasks that a certain action triggers