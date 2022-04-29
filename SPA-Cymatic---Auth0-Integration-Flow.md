

# SPA:  Add Cymatic session tracking to your Singe Page  application (React, Vue, Angular).



## First setps

By configuring this step, Cymatic will be able to provide deeper level insights into your user’s risks and activity. In order to provide this capability, Cymatic needs to know about your users.  Instead of having to map your users to Cymatic, Cymatic offers an easy way to do this mapping for you through the use of a Cymatic session cookie.  In order for Cymatic to identify your users, please create a session cookie by following the steps below:

## Inside your App’s local code folder install Cookie Parser library in your cmd terminal by typing:
`npm install cookie-parser`

## Install the following dependencies (we recommend install the versions showed here):
```
"react-dom": "^16.8.6",
    "react-router-dom": "^5.2.0",
```

## Now lets add some code to your App locally, any code editor can be used:

- First of all you must indicate on the package.json file inside your App’s local foler, the npm and node versions (add them in the first object found on the package.json file):

```
 "engines": {
    "npm": "8.1.2",
    "node": "16.13.2"
  },
```

- Now, inside your package.json, modify the “start” script with the following command (do not delete the rest of the scripts):

```  
"scripts": {
    "start": "node server"
  },
```

- Open the server.js file and declare cookieParser variable.

```javascript
var cookieParser = require('cookie-parser');
```

- Inside the server.js file Modify the port value as seen below


```javascript
const port = process.env.PORT || 3000; 
```

- Open now the dockerignore file and delete the next lines:

```
build/
npm-debug.log*
```

## Copy and paste the next code after the “port” constant declaration (the step before). Please do not erase any other lines of codes within this file.

```javascript
app.use(cookieParser());
app.use(function (req, res, next) {
  if (Object.keys(req.cookies).find((c) => c.match("authenticated"))) {
    res.cookie("cymatic", "Cookie installed"); // Add cookie for cymatic on open session
 } else {
    res.clearCookie("cymatic"); // Remove cookie;
  }
  return next();
});
```


## After installing the cookieParser library and modifying the server.js file, lets allow Cymatic to trust your Auth0 account domain:

*If you'd rather watch a video on this, please go [here](https://youtu.be/xtyAjO_IATY).*  

In this example, <http://localhost:3000> is our application's FQDN and <https://dev-xza5b0nd.us.auth0.com> is Auth0's FQDN (where user's login, register, change passwords, etc.). Let's make sure Cymatic trusts and allows Auth0's domain by adding it as an "Additional Url"

1.  Following on from the first setps, click on 'Settings' found in the left-hand menu bar.
2.  Under 'General -> Site', expand the 'Site Restrictions' section and add your Auth0 FQDN in the 'Additional URL' field.  You will not need to add a Key/Value pair.  Leave these blank.  
3.  Click 'Save Changes'.  You will now be exited out of the site creation wizard and ready to connect Cymatic with your Auth0 environment.


### Finally, you will need to load and initialize Cymatic’s script on your application.  Please note that this step is in addition to Step 3.3 above as we are now initializing Cymatic within your application, not Auth0’s login flow.  The src URL will be the same, however.

```html
<head>
  <script src="https://sdk.cymatic.io/company_id/site_id/sdk"></script>
  <script>CymaticXid.init()</script>
</head>
```
