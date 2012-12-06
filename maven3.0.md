[refer](http://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)

mvn dependency:copy-dependencies
_**mvn dependency:help**_


the default lifecycle has the following build phases (for a complete list of the build phases, refer to the Lifecycle Reference):

(1)validate - validate the project is correct and all necessary information is available 

(2)compile - compile the source code of the project 

(3)test - test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed 

(4)package - take the compiled code and package it in its distributable format, such as a JAR. 

(5)integration-test - process and deploy the package if necessary into an environment where integration tests can be run 

(6)verify - run any checks to verify the package is valid and meets quality criteria 

(7)install - install the package into the local repository, for use as a dependency in other projects locally 

(8)deploy - done in an integration or release environment, copies the final package to the remote repository for sharing with other developers and projects 