Genkan has been ported to use MySQL as the backend data store for TourisitX. The upstream can be found [here](https://github.com/TanukiHQ/Genkan).

Genkan is located in `/app/genkan`. In order to access API functions, you will need to import/require `/app/genkan/genkan.js`. 
However, if you need to use low-level functions, you will need to import/require the respective js file. **Do not use these files unless you know exactly what you are doing. Usage of these files may destroy the user table.**

## How to use Genkan
```js
const genkan = require('<relative path>/app/genkan/genkan')
...
```

> **Note**
> `require` is recommended, refrain from using `import` since it is untested with the upstream and may cause functions to misbehave.

# API Functions
- `.getUserByID(uid, ())` - Retrieve user object from database using the user ID. Returns object.
- `.getUserBySession(sid, ())` - Retrieve sanitised user object from database using Session ID. Returns object.
- `.getUserBySessionAsync(sid)` - Same as isLoggedin but doesn't use callbacks. Support async/await
- `.getUserBySessionDangerous(sid, ())` - Retrieve raw user object from database using Session ID. Returns object. **Refrain from using this unless you really need to access sensitive information such as the password hash**.
- `.isLoggedin(sid, ())` - Check whether the user is logged in with a valid session. Returns boolean.
- `.isLoggedinAsync(sid)` - Same as isLoggedin but doesn't use callbacks. Support async/await
- `.setPassword(sid, newPassword, ())` - Update a user's password by using their session ID. Returns boolean.

# Low-level Functions
Just don't touch them or use them. If you know what you're doing, you would not be looking at this. You would be looking at the source files for Genkan already.

# Support async/await
```js
const genkan = require('<relative path>/app/genkan/genkan')

router.get('/test', async (req, res) => {
     var sid = req.signedCookies.sid
     var user = await genkan.getUserBySessionAsync(sid)
     // User will be a JSON object, can do things with it...
}
```

# Middleware
You can use the following middleware to aid in authentication and protecting certain pages.

**Administrators-only**
```js
const adminAuthorisationRequired = (req, res, next) => {
    genkan.isAdmin(req.signedCookies.sid, (result) => {
        if (result !== true) {
            const metadata = {
                meta: {
                    title: '403',
                    path: false,
                },
                nav: {},
            }
            res.status = 403
            return res.render('403', metadata)
        }

        return next()
    })
}

router.use(adminAuthorisationRequired)
```

**Login required**
```js
const loginRequired = (req, res, next) => {
    genkan.isLoggedin(req.signedCookies.sid, (result) => {
        if (result !== true) {
            res.status = 401 
            return res.redirect(302, '/id/login?required=1')
        }

        return next()
    })
}

// Using for all endpoints in the router
router.use(loginRequired)

// For only specific endpoints
router.get('/...', loginRequired, (req, res) => { ... }
```