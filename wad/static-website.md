mkdir ass4
cd ass4 

npm init -y

npm install express

mkdir public 

now create files :
- public/index.html
- server.js

inside server.js write the following code:

const express = require('express');

const app = express();


app.use(express.static('public'));

app.listen(4000, () => {
    console.log(`Server running at http://localhost:4000`);
});


and inside public/index.html write the following code:
<!DOCTYPE html>
<html>
<head>
    <title>Static Website</title>
</head>
<body>

    <h1>Welcome to My Static Website</h1>
    <p>This website served using Node.js and Express.</p>

</body>
</html>