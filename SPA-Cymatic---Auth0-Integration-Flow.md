

# SPA:  Add Cymatic session tracking to your Singe Page  application (React, Vue, Angular).



## First setps

By configuring this step, Cymatic will be able to provide deeper level insights into your user’s risks and activity. In order to provide this capability, Cymatic needs to know about your users.  Instead of having to map your users to Cymatic, Cymatic offers an easy way to do this mapping for you through the use of a Cymatic session cookie.  In order for Cymatic to identify your users, please create a session cookie by following the steps below:

## Inside your App’s local code folder install Cookie Parser library in your cmd terminal by typing:
`npm install cookie-parser`


## Now lets add some code to your App locally, any code editor can be used:

- Declare cookieParser variable at the top of the server.js file

`var cookieParser = require('cookie-parser');`

`Modify the port value as seen below`

`const port = process.env.PORT || 3000; `


## Copy and paste the next code after the “port” constant declaration (the step before). Please do not erase any other lines of codes within this file.

`app.use(cookieParser());`

`app.use(function (req, res, next) {`

  `if (Object.keys(req.cookies).find((c) => c.match("authenticated"))) {`

    `res.cookie("cymatic", "Cookie installed"); // Add cookie for cymatic on open session`

  `} else {`

    `res.clearCookie("cymatic"); // Remove cookie;`

  `}`

  `return next();`

`});`


## After installing the cookieParser library and modifying the server.js file, a quick configuration in Cymatic’s App must be done:

- First the site’s URL must be setted at Cymatic’s App dashboard (https://sso-auth.cymatic.io/) :

  - Enter your site’s settings/general/site and in the Edit site section set the Site URL (e.g., https://cymaticandauth0.herokuapp.com).
  - Below the Site URL field, open the Site restrictions dropdown and set the Additional URL as https://dev-b7n9v5fi.us.auth0.com and click on the Save Changes button.

## After installing the cookieParser library and modifying the server.js file, a quick configuration in Cymatic’s App must be done:


### We are almost done, now the Close Session feature must be configured.

- In Site’s setting page, click in Sessions section and set the Close Session URL:

 https://devb7n9v5fi.us.auth0.com/v2/logout?returnTo=YOUR_APP_URL&client_id=YOUR_AUTH0_APPLICATION_CLIENT_ID

- On the method field, select “GET”.


## Finally, you will need to load and initialize Cymatic’s script on your application.  Please note that this step is in addition to Step 3.3 above as we are now initializing Cymatic within your application, not Auth0’s login flow.  The src URL will be the same, however.

`<head>`

  `<script src="https://sdk.cymatic.io/company_id/site_id/sdk"></script>`

  `<script>CymaticXid.init()</script>`

`</head>`
