## These instructions are no longer valid as the meta-buildpack has been deprecated.

1. Create a directory for source code <source dir>
1. cd \<source dir\>
1. Clone the meta-buildpack GitHub repository <https://github.com/cf-platform-eng/meta-buildpack.git>
1. Clone the Black Duck Software hub-cf GitHub repository <https://github.com/blackducksoftware/hub-cf.git>
1. Change directory to \<source dir\>/meta-buildpack
1. Build the Buildpack `./build`
1. Change directory to \<source dir\>/hub-cf
1. Build the Service Broker and Decorator  `./gradlew build`
----
<table width="100%" border="0">
  <tr>
    <th width="50%" align="left"><a href="https://github.com/blackducksoftware/hub-cf/wiki/_Prerequisites">&lt;-
 Previous (Prerequisites)</a></th>
    <th width="50%" align="right"><a href="https://github.com/blackducksoftware/hub-cf/wiki/_Configuring%20and%20Installing%20the%20Service%20Broker">Next -&gt; (Configuring and Installing the Service Broker)</a></th>
  </tr>
</table>