1. Create a directory for source code <source dir>
1. cd \<source dir\>
1. Clone the meta-buildpack GitHub repository <https://github.com/cf-platform-eng/meta-buildpack.git>
1. Download the black-duck-broker and black-duck-decorator zip file of the release version you wish to use from <https://github.com/blackducksoftware/hub-cf/releases>
1. Unzip the broker `unzip black-duck-broker-<version> -d hub-cf`
1. Unzip the decorator `unzip black-duck-decorator-<version> -d hub-cf/black-duck-decorator`
1. Change directory to \<source dir\>/meta-buildpack
1. Build the Buildpack `./build`