## [Usermanager](https://github.com/baptiste333/simpleusermanager/wiki/)[.login](#)(con, username, password, callback)
* con [\<Mysql\>](https://www.npmjs.com/package/mysql#introduction) - mysql object for communicate to db
* username \<String\> - username
* password \<String\> - password of user
* callback \<function\> - callback function when user is logged
```js
// Example using express, mysql and simpleusermanager
var manager = require(simpleusermanager)
const express = require('express');
var mysql = require('mysql');

var con = mysql.createConnection({
  // Setup your mysql object
});

const app = express();
app.post('/login',function(req,res){
    var username = req.body.username, password = req.body.password
    usermanager.login(con, username, password, function(err, data) {
        if (err) throw err;
        console.log(data.id);
    });
});
```

## [Usermanager](https://github.com/baptiste333/simpleusermanager/wiki/)[.register](#)(con, username, password, email, callback)
* con [\<Mysql\>](https://www.npmjs.com/package/mysql#introduction) - mysql object for communicate to db
* username \<String\> - username
* password \<String\> - password of user
* email \<email\> - email of user
* callback \<function\> - callback function when user is registered
```js
// Example using express, mysql and simpleusermanager
var manager = require(simpleusermanager)
const express = require('express');
var mysql = require('mysql');

var con = mysql.createConnection({
  // Setup your mysql object
});

const app = express();
app.post('/register', function(req, res) {
  var body = req.body
  usermanager.register(con, body.username, body.password, body.email, function(err, result) {
    if (err) throw err
    res.redirect(url.login)
  })
})
```

## [Usermanager](https://github.com/baptiste333/simpleusermanager/wiki/)[.getUserIdByUsername](#)(con, username, callback)
* con [\<Mysql\>](https://www.npmjs.com/package/mysql#introduction) - mysql object for communicate to db
* username \<String\> - username
* callback \<function\> - callback function 
```js
// Example using mysql and simpleusermanager
var manager = require(simpleusermanager)
var mysql = require('mysql');

var con = mysql.createConnection({
  // Setup your mysql object
});

manager.getUserByUsername(con, 'ekazuki', function(err, id) {
  console.log(id)
});
```
