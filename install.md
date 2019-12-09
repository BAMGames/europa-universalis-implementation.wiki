#Installation

Warning: this section needs development skills.

To install the application, you need to clone the project.
You have two options:
 - Install only the client.
 - Install the whole application.

##Install the client

To run the client, you will need to add the unfolding library to a fake local file repository.
It is done as follows (in the eu-front-client project):

`mvn org.apache.maven.plugins:maven-install-plugin:2.3.1:install-file -Dfile=lib/unfolding.0.9.9beta.jar -DgroupId=de.fhpotsdam.unfolding -DartifactId=unfolding -Dversion=0.9.9 -Dpackaging=jar -DlocalRepositoryPath=repo`

##Install the whole

You will need an application server (example with tomcat 8 in this page) and a database (example with Mysql here).