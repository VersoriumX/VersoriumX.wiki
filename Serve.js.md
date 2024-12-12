const express = require('express');
const app = express();
const port = 3000;

app.use(express.static('public'));

app.get('/data', (req, res) => {
    res.sendFile(__dirname + '/public/WBTC.json');
});

app.listen(port, () => {
    console.log(`Server is running at http://localhost:${8080}`);
});