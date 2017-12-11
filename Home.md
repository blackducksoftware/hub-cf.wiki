# [Prerequisites](https://github.com/blackducksoftware/hub-cf/wiki/Prerequisites)
# Obtaining the Decorator and Service Broker
## [Using the latest from source - **\*\*Recommended\*\***](https://github.com/blackducksoftware/hub-cf/wiki/Using%20the%20latest%20from%20source)
## Using a previous release
# [Configuring and Installing the Service Broker](https://github.com/blackducksoftware/hub-cf/wiki/Configuring%20and%20Installing%20the%20Service%20Broker)
# [Installing the Buildpack and Decorator Buildpack](https://github.com/blackducksoftware/hub-cf/wiki/Installing%20the%20Buildpack%20and%20Decorator%20Buildpack)

## Step-by-step guide
### Obtaining and Building the Decorator and Service Broker
1. Create a directory for source code <source dir>
1. cd \<source dir\>
1. Clone the meta-buildpack GitHub repository <https://github.com/cf-platform-eng/meta-buildpack.git>
1. Clone the Black Duck Software hub-cf GitHub repository <https://github.com/blackducksoftware/hub-cf.git>
1. Change directory to \<source dir\>/meta-buildpack
1. Build the Buildpack `./build`
1. Change directory to \<source dir\>/hub-cf
1. Build the Service Broker and Decorator  `./gradlew build`

### Configuring and Installing the Service Broker
1. Log in to Cloud Foundry as *admin*
1. Create an *org/space* named *black-duck-hub-service-broker/broker*, respectively
1. Target the *black-duck-hub-service-broker/broker* org/space
1. Push the black-duck-broker to Cloud Foundry with the *--no-start* flag
1. Run `cf set-env black-duck-broker <environment variable> <environment variable value>`, replacing \<environment variable\> and \<environment variable value\> for **each** of the variable/value combinations in the following table:
   <table>
     <tr>
       <th>Environment Variable</th>
       <th>Value</th>
     </tr>
     <tr>
       <td>HUB_HOST</td>
       <td>The address of your Black Duck Software Hub instance</td>
     </tr>
     <tr>
       <td>HUB_LOGIN</td>
       <td>JSON encoded value with the following format: <br/>
           <pre lang="JSON"> 
           {"identity":"&lt;identity value&gt;", "password":"&lt;password value&gt;"}
           </pre>
           <ul>
             <li>edit <b>&lt;identity value&gt;</b> to be the account username on your Black Duck Hub instance</li> 
             <li>edit <b>&lt;password value&gt;</b> to be the account password for the user in "identity"</li>
           </ul>
       </td>
     </tr>
     <tr>
       <td>HUB_PORT</td>
       <td>The port on which your instance of the Black Duck Hub is listening if different than 443</td>
     </tr>
     <tr>
       <td>HUB_SCHEME</td>
       <td>Either "http" or "https" depending on your Black Duck Hub network setup</td>
     </tr>
     <tr>
       <td>SECURITY_USER_NAME</td>
       <td>Can be anything as this will also be supplied to Cloud Foundry when the service broker is created and is used to authenticate Cloud Foundry to the service broker</td>
     </tr>
     <tr>
       <td>SECURITY_USER_PASSWORD</td>
       <td>Can be anything as this will also be supplied to Cloud Foundry when the service broker is created and is used to authenticate Cloud Foundry to the service broker</td>
     </tr>
   </table>
1. Push the black-duck-broker to Cloud Foundry with the *-p build/distributions/\*.zip* flag
1. Target the *system* org
1. Create the service broker `cf csb black-duck-broker <SECURITY_USER_NAME> <SECURITY_USER_PASSWORD> http://<location of the service broker app>`
1. Enable service access `cf service-access -b black-duck-broker`
1. Enable services and plans for all developers through marketplace `cf enable-service-access black-duck-scan`

### Installing the Buildpack and Decorator Buildpack
1. Change directory to \<source dir\>/meta-buildpack
1. Install the meta-buildpack `./upload`
1. Change directory to \<source dir\>/hub-cf/black-duck-decorator
1. Install the Black Duck Decorator `./upload`