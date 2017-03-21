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


*