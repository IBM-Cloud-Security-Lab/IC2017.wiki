Welcome to the IC2017 wiki!

# Security for the Cloud - Lab

Key Areas Covered

## Identity & Access
## Network Security
## Data Protection
## Secure Dev-Ops
## Security Monitoring & Intelligence



# Hands-on Lab Session Number: 3024





## Lab Owners

#### Sreekanth (Sreek) Iyer
Cloud Security Architect - IBM Watson & Cloud Platform - Security Developer Services

#### Karna Bojjireddy (Karna)
Program Director, Offering Management and Strategy - IBM Watson & Cloud Platform - Security Developer Services

#### Jeffrey Kwong
Software Engineer - Cloud Architecture & Solution Engineering


***
# Pre-requisites

* You should have an IBM ID and registered for using IBM Bluemix https://console.ng.bluemix.net 
* You should have a github account and access to https://github.com/ibm-cloud-architecture/refarch-cloudnative 


# Software Installation

* This lab uses an Ubuntu 14_04 image with some additional softwares installed. If you don't have that image, please follow the per-requisite software installation steps.

* Open a terminal window and create a IC2017 directory in your home directory and ensure the git clone commands are done inside this directory for easy of use. 

        //change to the home directory
        cd 

        //Remove the directory if there’s already one existing to pull down the latest code
        rm –rf IC2017
        mkdir IC2017 

If you get permission errors with any of the install or run commands in this lab exercise, please prefix sudo to the # command.

# Create security services & database instances

* Create an instance of AppID Service
  * https://console.ng.bluemix.net/catalog/services/app-id

* Create an instance of Application Security on Cloud
  * https://console.ng.bluemix.net/catalog/services/application-security-on-cloud/  

* Create an instance of a IBM Key Protect service
  * https://console.ng.bluemix.net/catalog/services/key-protect/ 

* Create an instance of a Access Trail service
  * https://console.ng.bluemix.net/catalog/services/access-trail/ 

* Create the Database service instance (Cloudant NoSQL DB)
  * https://console.ng.bluemix.net/catalog/services/cloudant-nosql-db
  * Name your Cloudant service name like refarch-cloudantdb

# Create and deploy the microservices

* Create the Customer Microservice
  * Follow the instructions here –  https://github.com/IBM-Cloud-Security-Lab/refarch-cloudnative-micro-customer
  * Do a single click deploy using the create toolchain button.


* Create the web-UI microservice
  * Follow the instructions in this link - https://github.com/IBM-Cloud-Security-Lab/refarch-cloudnative-bluecompute-web

      
           cd ~/IC2017
           git clone https://github.com/IBM-Cloud-Security-Lab/refarch-cloudnative-bluecompute-web.git
           cd refarch-cloudnative-bluecompute-web/StoreWebApp/
           cf login
           cf push -n {your_app_host_name} -d {your_domain_name}

           // For example - cf push -n bluecompute-web-yourname -d mybluemix.net 
        


# Application Identity Integration  (AppID)

* Edit the **package.json** file to include the following packages

              "bluemix-appid": "1.0.0",
              "log4js": "^1.1.0",
              "passport": "^0.3.2"


* Updated **app.js** file as below


`//appid Changes`

`var passport = require('passport');`
`var WebAppStrategy = require('bluemix-appid').WebAppStrategy;`
`var cfEnv = require("cfenv");`


`//appid changes`
`app.use(passport.initialize());`

`// Below URLs will be used for AppID OAuth flows`
`var LANDING_PAGE_URL = "/";`
`var LOGIN_URL = "/ibm/bluemix/appid/login";`
`var LOGIN_ANON_URL = "/ibm/bluemix/appid/loginanon";`
`var CALLBACK_URL = "/ibm/bluemix/appid/callback";`
`var  LOGOUT_URL = "/ibm/bluemix/appid/logout";`


`//appid changes`
`// Configure express application to use passportjs`
`app.use(passport.initialize());`
`app.use(passport.session());`

`var cfEnv = require("cfenv");`
`var AppIDCredentials, bluemixAppRoute;`
`try {`
  `AppIDCredentials = cfEnv.getAppEnv().services.AdvancedMobileAccess[0].credentials;`
  `bluemixAppRoute = cfEnv.getAppEnv().url;`
`} catch(err) {`
  `throw ('This sample should not work locally, please push the sample to Bluemix.');`
`}`

`module.exports = {`
  `authorizationEndpoint: AppIDCredentials.authorizationEndpoint,`
  `tokenEndpoint: AppIDCredentials.tokenEndpoint,`
  `clientId: AppIDCredentials.clientId,`
  `secret: AppIDCredentials.secret,`
  `redirectURL: bluemixAppRoute + '/oauth-callback'`
`};`

`// Configure passportjs to use WebAppStrategy`
`passport.use(new WebAppStrategy({`
	`tenantId: "XXXXXXX",`
	`clientId: "XXXXXXXX",`
	`secret: "XXXXXX",`
	`oauthServerUrl: "https://URL",`
	`redirectUri: "https://APP URL"+ CALLBACK_URL`
  `}));`


  `// Configure passportjs with user serialization/deserialization. This is required`
  `// for authenticated session persistence accross HTTP requests. See passportjs docs`
  `// for additional information http://passportjs.org/docs`
  `passport.serializeUser(function(user, cb) {`
  	`cb(null, user);`
  `});`

  `passport.deserializeUser(function(obj, cb) {`
  	`cb(null, obj);`
  `});`

  `// Explicit login endpoint. Will always redirect browser to login widget due to {forceLogin: true}.`
  `// If forceLogin is set to false redirect to login widget will not occur of already authenticated users.`
  `app.get(LOGIN_URL, passport.authenticate(WebAppStrategy.STRATEGY_NAME, {`
  	`successRedirect: LANDING_PAGE_URL,`
  	`forceLogin: true`
  `}));`

  `// Explicit anonymous login endpoint. Will always redirect browser for anonymous login due to forceLogin: true`
  `app.get(LOGIN_ANON_URL, passport.authenticate(WebAppStrategy.STRATEGY_NAME, {`
  	`successRedirect: LANDING_PAGE_URL,`
  	`allowAnonymousLogin: true,`
  	`allowCreateNewAnonymousUser: true`
  `}));`

  `// Callback to finish the authorization process. Will retrieve access and identity tokens/`
  `// from AppID service and redirect to either (in below order)`
  `// 1. the original URL of the request that triggered authentication, as persisted in HTTP session under WebAppStrategy.ORIGINAL_URL key.`
  `// 2. successRedirect as specified in passport.authenticate(name, {successRedirect: "...."}) invocation`
  `// 3. application root ("/")`
  `app.get(CALLBACK_URL, passport.authenticate(WebAppStrategy.STRATEGY_NAME));`

  `// Logout endpoint. Clears authentication information from session`
  `app.get(LOGOUT_URL, function(req, res){`
  	`WebAppStrategy.logout(req);`
  	`res.redirect(LANDING_PAGE_URL);`
  `});`

  `// Protected area. If current user is not authenticated - redirect to the login widget will be returned.`
  `// In case user is authenticated - a page with current user information will be returned.`
  `app.get("/protected", passport.authenticate(WebAppStrategy.STRATEGY_NAME), function(req, res){`
  	`res.json(req.user);`
  `});`

  `//appid changes end`




>Please note:
IBM’s statements regarding its plans, directions, and intent 
are subject to change or withdrawal without notice at IBM’s 
sole discretion.
Information regarding potential future products is intended to outline our general product direction and it should not be relied on in making a purchasing decision.
The information mentioned regarding potential future products is not a commitment, promise, or legal obligation to deliver 
any material, code or functionality. Information about potential future products may not be incorporated into any contract.
The development, release, and timing of any future features 
or functionality described for our products remains at our sole discretion.
Performance is based on measurements and projections 
using standard IBM benchmarks in a controlled environment. The actual throughput or performance that any user will experience will vary depending upon many factors, including considerations such as the amount of multiprogramming in
the user’s job stream, the I/O configuration, the storage configuration, and the workload processed. Therefore, no assurance can be given that an individual user will achieve results similar to those stated here.**

***


