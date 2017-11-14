# Introduction

This project is a tool that allows searching through the websites of German universities for certain keywords grouped in variables. The variables can then be portrayed in a geographic map indicating the universities where certain topics seem to be discussed a lot (at least when accepting the premise that the internal discussions are reflexted in the websites).

# The architecture

The project consists of three components. The SOLR-Nutch complex that downloads websites from the German universities und provides a machine readable index. The second component is a tomcat app that can be triggered and will use the SOLR-Server to retrieve data concerning the given variables storing the results in a mysql database. The third component is a php website that uses the mysql db and allows manipulation of the keywords and the creation of new projects. The process looks like this: 

![process modell](https://github.com/B3J4y/UniDisk/blob/master/doku/processmodell.png)

# How to deploy

* It is a time consuming and complex task setting up NUTCH and SOLR. Unfortunately, we cannot provide our setup as it would include the many GB of downloaded data and the very structure of our server configuration. At the moment, however, our setup is accessible [here](http://learnlib.soft.cs.uni-potsdam.de/solr/#/uni).

* The mysql structure of the database is found in the config folder
* The tomcat app is found in the crawler folder. You need to edit the properties file in webapp\WEB-INF\classes and the log4j file for your setup (enter mysql data and the configuration for your solr setup)
* the website can be hosted at any http server with php enabled. You need to edit php/config.php and js/loadData.js (enter the domain of the server where the tomcat app is deployed)

# How to use

You can have a peek at our deployment: http://fleckenroller.cs.uni-potsdam.de/diskurs/#. However, we the backend is NOT ACTIVE at the moment. The website can give you an overview about the functionalities and you can enter research projects for us (We will be happy to provide you with the data we found). Please contact dehne@uni-potsdam.de for any research colloboration or projects you have that would envolve this project.