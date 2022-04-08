# Installation

## Prerequisites

There are a few things you'll need to get started

- An Auth0 Account. You can [sign up for a free Auth0 account here](https://auth0.com/signup).
- A [Cymatic](https://cymatic.io/) account. You can [sign up for a free Cymatic account here.](https://cymatic.io/go/sign-up/)
- A Cymatic javascript snippet to add to your Auth0 site. You will generate this code snippet automatically during Cymatic signup or during the creation of each additional app you add within Cymatic.

## Step 1: Create a Cymatic account and integration snippet
*If you'd rather watch a video on this, please go [here](https://www.youtube.com/watch?v=N3CcQAyVOBY).*  

1. Signup for a free Cymatic account at: <https://cymatic.io/go/sign-up/> 
2. Choose either to sign up with your email address or via Google social login. 
3. Follow the steps to activate your account.
4. Name your Organization.  An Organization is your top level entity in Cymatic.  For example, Meta or Alphabet. We will also create your first company automatically to streamline your experience, but don't worry you can rename this later on.  
5. Once your Organization is created, you will see the organization screen.  Click on your newly created organization to create your first site.
6. Now let's create your first site. 
	- Enter a name for your site (the application you are protecting with Auth0).
	- Enter your site's URL.  We already added the protocol (HTTP/S), so please only enter www.your_domain.com or your_domain.com.  
	- Click 'Create Site'
7. Add the selectors specific to your Auth0 login form.  Unless you renamed the default selectors in your Auth0 forms, you can just add the following:
    - Login form selector: form
	- Username field selector: form input[type=email]
	- Password field selector: form input[type=password]
	- Submit button selector: form button[type=submit]
8. Click 'Continue'
9. Copy the snippet on the next screen to your clipboard.  You will need this in Step 3.  
10. Before moving further in the setup wizard, please go to Step 2 below.

## Step 2: Allow Cymatic to trust your Auth0 account domain 
*If you'd rather watch a video on this, please go [here](https://youtu.be/xtyAjO_IATY).*  

In this example, <http://localhost:3000> is our application's FQDN and <https://dev-xza5b0nd.us.auth0.com> is Auth0's FQDN (where user's login, register, change passwords, etc.). Let's make sure Cymatic trusts and allows Auth0's domain by adding it as an "Additional Url"

1.  Following on from Step 1, click on 'Settings' found in the left-hand menu bar.
2.  Under 'General -> Site', expand the 'Site Restrictions' section and add your Auth0 FQDN in the 'Additional URL' field.  You will not need to add a Key/Value pair.  Leave these blank.  
3.  Click 'Save Changes'.  You will now be exited out of the site creation wizard and ready to connect Cymatic with your Auth0 environment.

## Step 3 : Add Cymatic's integration snippet to Auth0's universal forms

### 3.1 Through LockJS
*If you'd rather watch a video on this, please go [here](https://youtu.be/I4KCWM3HVgs).*  

### Load Cymatic
1.  Log into the Auth0 UI and go to: 'Branding > Universal Login'
2.  Under 'Login' in the menu bar, click on 'HTML' if it is not highlighted.
3.  During your site creation in Step 1, you should have copied Cymatic's javascript snippet to your clipboard.  If you did not copy the snippet during site setup, you will need to go back through the setup process discussed in Step 1.

Add the first 2 lines of your Cymatic javascript snippet in the `<head>` section.

The Cymatic javascript snippet will look like the following **(DO NOT COPY THIS ONE.  YOUR SNIPPET WILL BE UNIQUE TO YOUR APPLICATION)**.
	
```html
<!-- Snippet for http://localhost:3000 -->
<script src="https://sdk.cymatic.io/company_id/site_id/sdk" ></script>
```

Here is an example with the script tag embedded within the Auth0 template:
![](https://lh6.googleusercontent.com/1yI1wK0KdBBuARr6lkZXG5SOsRAiGc0pbm_3UgsN42sTAsVPcl7E9dSRWqpDjSwGv1t9ly9PJQ7JJ2KLOKD0jrd6d5g9q-E603V_aUj7TbYPSD7s1J_0iNGLcTIjlkPCWdCE9CEk)

### Initialize Cymatic

We will initialize as soon as Auth0 shows the sign-in form through the Auth0 Lock mechanism
- Read more about Cymatic [script](https://github.com/cymaticsecurity/Docs/wiki/Client-side-script#v2)
- Read more about [selectors](https://www.w3.org/TR/selectors-3/#selectors)
- Read more about [Lock](https://auth0.com/docs/libraries/lock/lock-api-reference) and their [events](https://auth0.com/docs/libraries/lock/lock-api-reference#on-)

At the bottom of the HTML template after the line: lock.show(); add the following code:

```javascript
var lock = new Auth0Lock( ... );
```

In this case for `lock` variable we will listen for event `signin ready` and initialize the script as follow (if you did not customize the selectors, you can just copy and paste the code below): 

```javascript
    lock.on('signin ready', function(){
      CymaticXid.v2.init({
        login : {
          selector :'form',
          username :'form input[type=email]',
          password :'form input[type=password]',
          submit   :'form button[type=submit]'
        }
      });
    });
```

As soon as someone logins to your application, Cymatic will see this attempt and activate additional features in the platform. At this point, you can go back to the Cymatic UI and  see this data.

### 3.2 Through Liquid
Auth0 provides a new experience to customize the universal login, you can read more [here](https://auth0.com/docs/customize/universal-login-pages/universal-login-page-templates) or follow [this example](https://github.com/joshcanhelp/netlify-universal-login).

### Load Cymatic
Add this line of your Cymatic javascript snippet in the `<head>` section.

The Cymatic javascript snippet will look like the following **(DO NOT COPY THIS ONE.  YOUR SNIPPET WILL BE UNIQUE TO YOUR APPLICATION)**.
	
```html
<script src="https://sdk.cymatic.io/company_id/site_id/sdk" ></script>
```

### Initialize Cymatic

We will initialize as soon as Auth0 shows the sign-in form through the Auth0 liquid template
- Read more about Cymatic [script](https://github.com/cymaticsecurity/Docs/wiki/Client-side-script#v2)
- Read more about [selectors](https://www.w3.org/TR/selectors-3/#selectors)
- Read more about [liquid](https://shopify.github.io/liquid/basics/introduction/) and their [available variables](https://auth0.com/docs/customize/universal-login-pages/universal-login-page-templates#available-variables)

**Here is an example with the script tag embedded within the Auth0 template:**
```html
<!DOCTYPE html>
<html>
  <head>
    <script src='https://sdk.cymatic.io/company_id/site_id/sdk'></script>
    {%- auth0:head -%}
  </head>
  <body>
    {%- auth0:widget -%}
    <script>
      CymaticXid.v2.init({
        login : {
          selector :'form',
          username :'form input#username',
          password :'form input#password',
          submit   :'form button[type=submit]'
        }
      });
    </script>
  </body>
</html>
```

Make sure to set up your [Custom Domain](https://auth0.com/docs/customize/custom-domains), once is `verified` is time to set it up on your app.

**NodeJS regular web app**
```json
{
  "baseURL"       : "https://YOUR_DOMAIN",
  "issuerBaseURL" : "https://YOUR_CUSTOM_DOMAIN",
  "clientID"      : "YOUR_CLIENT_ID",
  "secret"        : "LONG_RANDOM_STRING",
  "clientSecret"  : "YOUR_CLIENT_SECRET",
  "authorizationParams" : {
    "response_type" : "code id_token"
  }
}
```

### NOTES
Turn off customize switches 

```
 Auth0 > Branding > Universal Login > Login
  Customize Login Page is `off`

 Auth0 > Branding > Universal Login > Password Reset
  Customize Password Reset Page is `off`

 Auth0 > Branding > Universal Login > Multi-factor Authentication
  Customize MFA Page is `off`
```

Application URIs

```
Auth0 > Applications > App > Settings

Allowed Callback URLs
https://YOUR_DOMAIN/callback

Allowed Logout URLs
https://YOUR_DOMAIN

Allowed Web Origins
https://YOUR_DOMAIN
```

When you `try` it out make sure it goes through your `custom domain` **not** through auth0's app domain


## Step 4 - Optional: Add Cymatic session tracking to your application
*If you'd rather watch a video on this, please go [here](https://youtu.be/n1jlcxrraYU).*

By configuring this optional step, Cymatic will be able to provide deeper level insights into your users' risks and activity. In order to provide this capability, Cymatic needs to know about your users.  Instead of having to map your users to Cymatic, Cymatic offers an easy way to do this mapping for you through the use of a Cymatic session cookie.  In order for Cymatic to identify your users, please create a session cookie by following the steps below:

Set a cookie when session is created
```javascript
res.cookie("cymatic", "some value");
```

Clear cookie when session is closed
```javascript
res.clearCookie("cymatic"); 
```

Finally, you will need to load and initialize Cymatic's script on your application.  Please note that this step is in addition to Step [3.3](##-Step-3-:-Add-Cymatic's-integration-snippet-to-Auth0's-universal-forms) above as we are now initializing Cymatic within your application, not Auth0's login flow.  The src URL will be the same, however.

```html
    <head>  
	    <script src="https://sdk.cymatic.io/company_id/site_id/sdk"></script>  
	    <script>CymaticXid.init()</script>  
    </head>
```