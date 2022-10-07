Apache Jena Fuseki is a SPARQL server. It can run as an operating system service, as a Java web application (WAR file), and as a standalone server. The following steps are required to run the Test suite against the Apache Jena Fuseki successfully.

* Fuseki instance running on localhost at port **3030**.
* A Dataset named **Test** is available in the Apache Jena Fuseki.
* Clone the enapso-graphdb-client repository and open it in VS editor.
* Open the terminal and run the **npm i** command (To install dependent packages successfully) on the terminal.
* Run the following command on the terminal to run the test suite against Apache Jena Fuseki.
    * **npm run test:fuseki**

Get the latest version of Apache jena Fuseki for free at https://jena.apache.org/download/index.cgi.