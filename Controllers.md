# Controllers
The following article briefly explains key points of each controller file.

## `AuthController.js`
This file handles user authentication for the entire system.

### Function Overview

#### `createAccount`
`createAccount` creates an account with the specified email and password as requested through the post reqest.  
```js
var post = req.body;
var accountDetails = {
    email: post.email,
    password: post.password
}
```
In order to check if the user is allowed to be created (since this is a closed system in which user registration is restricted) the *access code* supplied by the user is checked against the constant access code, **gorilla**.  
```js
if (post.accessCode === "gorilla")
```
If the access code matches, the user account will be created.
```js
User.create(accountDetails).exec(function(err, user) {
    if (err || user == undefined) {
      console.log("There was an error creating the user account on the database.");
      console.log("Error = " + err);
      res.serverError();
    } else {
      req.logIn(user, function(err) {
        if (err) {
          console.log("There was an error when trying to login the user after the account was just created");
          console.log("Error = " + err);
          res.serverError();
        } else {
          console.log(user);
          res.send({
            success: true
          });
        }
      });
    }
});
```
#### `login`
`login` logs a user in to the dashboard system. 
**Note**: The login system is currently broken.

#### `logout`
`logout` logs a user out of the system, and redirects to `/`.

```js
req.logout();
res.redirect('/');
```

## `UserController.js`
The `UserController` handles all server-side logic for managing users, and serving content to their respective pages.

### Function Overview
#### `admin`
The `admin` function serves the `admin/login` page.
```js
res.view('admin.login');
```

#### `createAccount`
The `createAccount` function serves the `admin/createAccount` page.
```js
res.view('admin/createAccount');
```

#### `editAccount`
The `editAccount` function handles the user request to edit personal user settings. 
These settings include:
- email
- password
After the user is identified and data is recieved from the database, the system determine what has been changed from the user.

```js
var changes = false;
if (post.email != undefined && post.email !== " ") {
    user.email = post.email;
    changes = true;
}
if (post.password != undefined && post.password !== " ") {
    user.password = post.password;
    changes = true;
}
if (changes == true) {
    user.save(function(err) {
        [...]
    });
}
```

#### `dashboard`
The `dashboard` function handles the route request from the user.  It serves the page, as well as the broadcasts.

Look up the `user`, and the `page`.  From the `page`, get the array of `broadcasts`.  The array should consist of a list of id's.  Becuase Node.js is async, some weird conditional statements have to be employed.  I will do my best to explain why I did what I did.

Declare var's
```js
var broadcastArr = currentPage.broadcasts;
var broadCastObj;
```

First weird conditional statement

```js
if (broadcastArr.length > broadCastObj.length) {
    [...]
}
```
The reason I started with this, is because of async. The system automatically runs the code in the most efficient manner.  It does not matter the order in which it is written, the compiler can rearrange it.  It does wonders for efficiency, but can cause a headache for the developers. If everything is wrapped inside of an if statement, the entire code block will have to be executed before anything else is done.  If there was no conditional, then the system would say:
- While im running through the `for` loop looking up broadcast objects, look for other code that I can run in parallel.
- System see's that the other code to run is sending `broadCastObj` to the page.
The problem is that `broadCastObj` is empty because the system did look up all of the broadcasts yet.

Thats prettym much the gist of that... 

## `BroadcastController.js`
The `BroadcastContoller` handles all of the logic and operatiosn for broadcasts.

### Function Overview
#### `new`
The `new` function creates a new broadcast object based on the params sent from the uesr.

The user and the page are looked up.  Data is gathered from the post request.  The only interesting happening thus far is creating the uniuqe ID for the broadcast object.  I call it the `bid`.

```js
var bid = Math.floor(Math.random() * 1000000000000000000000);

```

The broadcast is now created.

```js
Broadcast.create(broadcastData).exec(function(err, newBroadcast) {
    // Error handling
    [...]

```

In order to loop up the broadcasts later, the `bid` must be stored in an array in the `Page` object.  This makes scaling the application to span multiple servers much easier later down the road, assuming we get that far.

```js
// Initalize the array if it does not already exist
if (currentPage.broadcasts == null || currentPage.broadcasts == undefined) {
    currentPage.broadcasts = [];
}
currentPage.broadcasts.push(bid);
```
JavaScript has a handy dandy `push` function for arrays, that adds an element to the end of an array.  Nice. 

Now just save the page, and send the proper response to the page.

#### `delete`
The `delete` function deletes a broadcast object.

Look up the `user` and the `page`.  Then you can `destroy` the broadcast based on the `bid` supplied from the `post` request.

```js
Broadcast.destroy({ bid: post.bid }).exec(function(err) {
    [...]
```
Once it has been confirmed that the broadcast has actually been destroyed, we must also remove the `bid` from the array in the `page`.

```js
var id = post.bid;
var index = currentPage.broadcasts.indexOf(id);
if (index > -1) {
    currentPage.broadcasts.splice(index, 1);
}
currentPage.save(function(err) {
    [...]
});
```

#### `edit`
The `edit` function handles the request for if a user wants to edit a broadcast.

The `user` and the `broadcast` are looked up.  Then the system determines what the user wishses to be changed.

```js
var changes = false;
if (post.title != undefined) {
  currentBroadcast.title = post.title;
  changes = true;
}
if (post.date != undefined) {
  currentBroadcast.date = post.date;
  changes = true;
}
if (post.embedCode != undefined) {
  currentBroadcast.embedCode = post.embedCode;
  changes = true;
}
if (post.summary != undefined) {
  currentBroadcast.summary = post.summary;
  changes = true;
}
if (changes == true) {
  currentBroadcast.save(function(err) {
    [...]
}
```

## `PageController`
The `PageController` handles the server side logic for managing the overall page that houses the site contents.  Basically, the `Page` is just a container for all of the `broadcasts`.  Becuase this project is not really a blog, I cannot call it that... Otherwise I would.  The `PageController` will probably be extended to house the about page contents, and other content that might be dynamic. This is a global object, in which all users have access to it.

### Function Overview
#### `new`
The `new` function handles the request for a new blog.  This will have to be handled upon the first user being created.  

Again, the most interesting thing happening here is the `pid` creation.

```js
var pageData = {
  pid: Math.floor(Math.random() * 1000000000000000000000),
  broadcasts: []
};
```

After that, it is a standard object creation function.

```js
Page.create(pageData).exec(function(err, newPage) {
    [...]
});
```
