## Backend: MongoDB/Express
Daya data will be stored in a noSQL non-relational database, MongoDB, to play toward the following advantages:

  * Daya only has three models User, Event, and Comment that do not have complex relationships between each other.
  * The main data type across both models is text, with the possibility in the future of adding capability to post photos attached to events; making data types easy to manage.

### **Models**

```javascript const UserSchema = new Schema({
  username: {
    type: String,
    required: true
  },
  password: {
    type: String,
    required: true
  }
}, {
  timestamps: true
})


const EventSchema = new Schema({
    user: {
        type: Schema.Types.ObjectId, 
        ref: 'users'
    }, 
    title: {
        type: String, 
        required: true
    }, 
    category: {
        type: String, 
        required: true
    }, 
    date: {
        type: Date, 
        default: Date.now
    }
});
```

### Frontend: React/Node.js
We will use Axios to retrieve data from the backend. We will use React and Redux to update the data in the backend and render components to the user on the browser.

Technical challenges:
  * Fetching and reading data from MongoDB
  * Only showing data from the calendars that you follow on the newsfeed
  * Ordering events on newsfeed in chronological order
