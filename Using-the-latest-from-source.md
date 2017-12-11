1. Create a directory for source code <source dir>
1. cd \<source dir\>
1. Clone the meta-buildpack GitHub repository <https://github.com/cf-platform-eng/meta-buildpack.git>
1. Clone the Black Duck Software hub-cf GitHub repository <https://github.com/blackducksoftware/hub-cf.git>
1. Change directory to \<source dir\>/meta-buildpack
1. Build the Buildpack `./build`
1. Change directory to \<source dir\>/hub-cf
1. Build the Service Broker and Decorator  `./gradlew build`
