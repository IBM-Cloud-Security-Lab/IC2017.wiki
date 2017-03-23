Welcome to the IC2017 wiki!

# Security for the Cloud - Lab

Key Areas Covered

* Identity & Access
   * App ID
* Data Protection
   * Key Protect
* Secure Dev-Ops
  * Vulnerability Advisors for Containers
  * Application Security on Cloud  
* Security Monitoring & Intelligence
   * Access Trail
* Network Security
   * Concepts on network and application isolation 

# Hands-on Lab Session Number: 3024




## Lab Owners

#### Sreekanth (Sreek) Iyer
Cloud Security Architect - IBM Watson & Cloud Platform - Security Developer Services
sreek.iyer@in.ibm.com

#### Karna Bojjireddy (Karna)
Program Director, Offering Management and Strategy - IBM Watson & Cloud Platform - Security Developer Services
karub@us.ibm.com

#### Jeffrey Kwong
Software Engineer - Cloud Architecture & Solution Engineering
jkwong@ca.ibm.com

 ***
 # Pre-requisites

 * You should have an IBM ID and registered for using IBM Bluemix https://console.ng.bluemix.net 
 * You should have a github account and access to https://github.com/ibm-cloud-architecture/refarch-cloudnative 


 # Software Installation

 * This lab uses an Ubuntu 14_04 image with some additional softwares installed. If you don't have that image, please follow the pre-requisite software installation steps.

 * Open a terminal window and create a IC2017 directory in your home directory and ensure the git clone commands are done inside this directory for easy of use. 

 * change to the home directory and recreate the IC2017 directory. This is required as the code in this directory of your VM may be outdated. So we will clear and do it fresh.

                  cd
                  rm -rf IC2017
                  mkdir IC2017
                  cd IC2017

If you get permission errors with any of the install or run commands in this lab exercise, please prefix sudo to the # command.

# Create a New Space in Bluemix
1.	Login to IBM Bluemix using your IBM ID - https://console.ng.bluemix.net/ 
2.	Click on the Bluemix account in the top right corner of the web interface.
3.	Click Create a new space.
4.	Enter "cloudnative-dev" for the space name and complete the wizard.

### For details refer: https://console.ng.bluemix.net/docs/admin/orgs_spaces.html 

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
  * Do a single click deploy using the create toolchain button that you can find in this repository  –  https://github.com/IBM-Cloud-Security-Lab/refarch-cloudnative-micro-customer


* Create the web-UI microservice

         git clone https://github.com/IBM-Cloud-Security-Lab/refarch-cloudnative-bluecompute-web.git
         cd refarch-cloudnative-bluecompute-web/StoreWebApp/
         cf push -n <bluecompute-web-yourname> -d mybluemix.net
         // For example cf push bluecompute-web-myname -d mybluemix.net

  * For more details about the app refer to this link - https://github.com/IBM-Cloud-Security-Lab/refarch-cloudnative-bluecompute-web
  * Please note we are using the r2base and appid branches of this application for this Lab.


# Identity & Access  (App ID)


* Access your bluecompute web  application on Bluemix
  for example http://bluecompute-web-yourname.mybluemix.net/

* Observe that there is no authentication or user engagement enabled for this website. You also notice that you can access the Inventory page without being authenticated.

* Go to the newly created App ID service
* Select the **connections** tab
* Click on **create new connection**
* Select your bluecompute-web-app.
* Select **cancel** for the question on whether you want to restage your application now. We will restage the app after the below code changes.
* Check out the appid branch of the Web application 
  ```
   git checkout appid
   // push the changed code to Bluemix
   cf push -n <bluecompute-web-yourname> -d mybluemix.net
   ```

* Try accessing the same application http://bluecompute-web-yourapp/inventory
  * App ID will redirect you to the social login
  * Once authenticated, you should be able to access the inventory page and the details.

* Try accessing http://bluecompute-web-yourapp/inventory
  * App ID will redirect you to the social login page
  * Once authenticated the user details are displayed in the JSON format.
   
* Explore and understand the code changes made for AppID.

### For more details refer - https://console.ng.bluemix.net/docs/#services/appid/index.html

 # Data Protection

### Create a new customer record

```
# curl -X POST -H "Content-Type: application/json" -d '{"username": "foo1", "firstName": "foo", "lastName": "bar","imageUrl":"img", "email": "foo@bar.com"}' -i https://<your-app-route-name>/micro/customer  
```

### Verify the customer record created

Launch the Cloudant database console and check out the new customer record created.
* You can observe that the data is available unencrypted


### Re-deploy the customer microservice using the code from keyprotect branch

* Go to https://console.ng.bluemix.net/devops/toolchains
* Select the tool chain deployed for customer service
* Select the delivery pipeline
* Select the build card
* Select configuration menu
* Select the Input tab
* Change the branch from master to keyprotect
* Save

### Create a new customer record
```
# curl -X POST -H "Content-Type: application/json" -d '{"username": "foo2", "firstName": "foo", "lastName": "bar","imageUrl":"img", "email": "foo@bar.com"}' -i https://<your-app-route-name>/micro/customer 
```

### Launch the Cloudant database console and check out the new customer record created.
* You can observe that the customer data is encrypted 

### For more details refer - https://console.ng.bluemix.net/docs/services/keymgmt/index.html

# Secure Dev-Ops

## Vulnerability Advisor for Containers

*   Select the container row showing violation to see details of the container vulnerabilities
*   View the overview page
*   Click on the View Report
*   Click on Risk Analysis
*   Review the list of Vulnerable packages
*   Review Container Settings
*   Review Application Configurations
*   Review Docker Image Source
*   Review Manage Polices
*   Try deploying a new instance of the image through the Dashboard The updated policy blocks the deployment.
*   Fix the container settings related to password policies.
*   Fix the vulnerable packages in the container

### For details refer :
 [https://console.ng.bluemix.net/docs/containers/va/va_index.html](https://console.ng.bluemix.net/docs/containers/va/va_index.html)

## Application Security on Cloud
 ### Dynamic Scan

 * Create new Scan
 *  Select Web 
 *  Select Dynamic
 *  Select Public Network
 *  Input the URL for your application (check with the instructor)
 *  Select Staging site
 *  Does your app require users to login.? Yes/No
 *  Click Continue
 *  Select URL Verification
 *  Click download and get the verification file
 *  Copy or save the file into `~/IC2017/refarch-cloudnative-bluecompute-web/StoreWebApp/public` directory
 *  `cf push -n bluecompute-web-yourname -d mybluemix.net`
 *  Get back to the AppScan Service window
 *  Click Verify
 *  Start Scan
 *  On completion on the scan, you will receive an email on your mailbox.
 *  Download the scan report
 *  Discuss the scan report

For details on Mobile Analysis, Static Analysis, Dynamic Analysis refer : 
[https://console.ng.bluemix.net/docs/services/ApplicationSecurityonCloud/index.html](https://console.ng.bluemix.net/docs/services/ApplicationSecurityonCloud/index.html)

# Security Monitoring and Intelligence (Access Trail)

* Select the Access Trail
* View access trail for calls made to Key Protect APIs
* Explore the Advanced View for Access Trail
