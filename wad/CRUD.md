npm init -y

npm install express mongoose

create 2 folder 
models
routes

now create files :
- models/User.js
- routes/userRoutes.js
- server.js

inside models/User.js write the following code:
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
    name: String,
    email: String
});

const User = mongoose.model('User', userSchema);

module.exports = User;

inside routes/userRoutes.js write the following code:
const express = require('express');
const router = express.Router();

const user = require('../models/User');

router.post("/add" , async (req , res) => {
    const { name , email } = req.body;
    const newUser = new user({
        name,
        email
    });

    await newUser.save();
    res.json({ message: "User added successfully!" });
})

router.get("/users" , async (req , res) => {
    const users = await user.find();
    res.json(users);
})

router.put("/update/:id" , async (req , res) => {
    const { id } = req.params;
    const { name , email } = req.body;
    await user.findByIdAndUpdate(id , { name , email });
    res.json({ message: "User updated successfully!" });
})

router.delete("/delete/:id" , async (req , res) => {
    const { id } = req.params;
    await user.findByIdAndDelete(id);
    res.json({ message: "User deleted successfully!" });
})

module.exports = router;

inside server.js write the following code:
const express = require('express');
const mongoose = require('mongoose');

const app = express();
app.use(express.json());

// connect to MongoDB
mongoose.connect('mongodb://localhost:27017/ass5')
    .then(() => console.log('MongoDB connected'))
    .catch(err => console.log(err));

const userRoutes = require('./routes/userRoutes');
app.use("/" , userRoutes);

app.listen(4000, () => {
    console.log(`Server running at http://localhost:4000`);
});


to run the server use the command
node server.js

use postman or thunderclient to test the API endpoints.