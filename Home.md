## Prerequisites
* Installed Open Source Cloud Foundry environment
* Access to the Cloud Foundry environment admin account 

## Step-by-step guide
### Obtaining and Building the Decorator and Service Broker
1. Create a directory for source code <source dir>
1. cd \<source dir\>
1. Clone the meta-buildpack GitHub repository <https://github.com/cf-platform-eng/meta-buildpack.git>
1. Clone the Black Duck Software hub-cf GitHub repository <https://github.com/blackducksoftware/hub-cf.git>
1. Change directory to \<source dir\>/meta-buildpack
1. Build the Buildpack `./build`
1. Change directory to \<source dir\>/hub-cf/black-duck-decorator
1. Build the Decorator  `./gradlew build`
1. Change directory to \<source dir\>/hub-cf/black-duck-broker
1. Build the Service Broker `./gradlew build`

### Configuring and Installing the Service Broker
1. Log in to Cloud Foundry as *admin*
1. Create an *org/space* named *black-duck-hub-service-broker/broker*, respectively
1. Target the *black-duck-hub-service-broker/broker* org/space
1. Edit manifest.yml; Modify the following
    * **HUB_HOST** to the address of your Black Duck Software Hub instance
    * **HUB_LOGIN** JSON encoded value with the following format:
        ```JSON
        {"identity":"<identity value>", "password":"<password value>"}
        ```
        * edit **\<identity value\>** to be the account username on your Black Duck Hub instance
        * edit **\<password value\>** to be the account password for the user in "identity"
    * **HUB_PORT** to the port on which your instance of the Black Duck Hub is listening if different than 443
    * **HUB_SCHEME** – either "http" or "https" depending on your Black Duck Hub network setup
    * **SECURITY_USER_NAME** can be anything as this will also be supplied to Cloud Foundry when the service broker is created and is used to authenticate Cloud Foundry to the service broker
    * **SECURITY_USER_PASSWORD** can be anything as this will also be supplied to Cloud Foundry when the service broker is created and is used to authenticate Cloud Foundry to the service broker
1. Push the black-duck-service-broker to Cloud Foundry
1. Target the *system* org
1. Create the service broker `cf csb black-duck-broker <SECURITY_USER_NAME> <SECURITY_USER_PASSWORD> http://<location of the service broker app>`
1. Enable service access `cf service-access -b black-duck-broker`
1. Enable services and plans for all developers through marketplace `cf enable-service-access black-duck-scan`

### Installing the Buildpack and Decorator Buildpack
1. Change directory to \<source dir\>/meta-buildpack
1. Install the meta-buildpack `./upload`
1. Change directory to \<source dir\>/hub-cf/black-duck-decorator
1. Install the Black Duck Decorator `./upload`