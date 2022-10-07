Ontotext GraphDB is a graph database and knowledge discovery tool compliant with RDF and SPARQL and available as a high-availability cluster. Ontotext GraphDB is used in various European research projects.
The following steps are required to run the Test suite against the Ontotext GraphDB successfully.

* GraphDB instance running on localhost at port **7200**.
* A repository named **Test** is available in the Ontotext GraphDB.
* Clone the enapso-graphdb-client repository and open it in VS editor.
* Open the terminal and run the **npm i** command (To install dependent packages successfully) on the terminal.
* Run the following command on the terminal to run the test suite against Ontotext GraphDB
     * **npm test** or **npm run test:ontotext-graphDB**

Get the latest version of GraphDB for free at https://www.ontotext.com/products/graphdb/.