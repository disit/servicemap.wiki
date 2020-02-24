## Install virtuoso
install needed packages:

    sudo apt-get install git
    sudo apt-get install automake libtool flex bison gperf gawk m4
    sudo apt-get install make
    sudo apt-get install libssl1.0-dev
    sudo apt-get install net-tools

get virtuoso from git, compile and install

    git clone https://github.com/openlink/virtuoso-opensource.git`
    cd virtuoso-opensource
    git checkout v7.2.4.2
    ./autogen.sh
    ./configure
    make
    sudo make install
    cd /usr/local/bin
    sudo ln -s /usr/local/virtuoso-opensource/bin/virtuoso-t
    sudo ln -s /usr/local/virtuoso-opensource/bin/isql isql-vt

## Install ServiceMap
install needed packages:

    sudo apt-get install tomcat8
    sudo apt-get install java-openjdk-8
    sudo apt-get install mysql
    sudo apt-get install ant

get ServiceMap from github and build it (or use the war in the bin directory)

    git clone https://github.com/disit/servicemap

    #build servicemap (using ant)
    cd servicemap
    ./build.sh

    cd install
    # create virtuoso service on systemd
    sudo ./virtuoso-service-install.sh
    sudo service virtuoso start    

    # create users for mysql (edit the file to change the password)
    sudo mysql < mysql-users.sql
    
    # create db, tables and data
    sudo mysql < ServiceMap-structure.sql
    sudo mysql < ServiceMap-data.sql

Edit the servicemap.properties to set at least the db connection properties (user and password), and the token of mapbox to be used for map requests.

    # install
    sudo ./servicemap-install.sh

This script works fully only on tomcat8, it 

1. loads and initialize the ontologies used by servicemap on virtuoso using the script *update-ontology.sh*
2. creates the directory for servicemap on /var/lib/tomcat8 and /var/log/tomcat8
3. copies the servicemap settings in /var/lib/tomcat8/servicemap
4. initializes virtuoso
5. loads on virtuoso some services (museums and historical buildings) getting them from dbpedia using a federated sparql query

Open http://localhost:8080/ServiceMap, in case of problems you can use http://localhost:8080/ServiceMap/conf.jsp (only from localhost or 192.168.0.x ip address) to see the configuration loaded

## Loading custom/updated ontologies

Ontologies used by servicemap are located in the ontologies directory, the *install/update-ontologies.sh* script loads on virtuoso all the ontologies listed in the file *install/ontologies.list*, all ontologies are loaded in a single graph named "http://www.disit.org/km4city/resource/Ontology", after loading all the ontologies in the graph it is executed the command "rdfs_rule_set ('urn:ontology', 'http://www.disit.org/km4city/resource/Ontology')" that prepare the inference model used by ServiceMap.

To add a new ontology or change/update one already present you need to add its file on the ontology directory and then add or update the corresponding line in the *ontologies.list* file and then execute the *update-ontologies.sh* script.

## Notes on using custom ontologies

The queries performed by SerivceMap use virtuoso inference when searching for services based on categories, for performance reasons the SPARQL queries performed by ServiceMap use inference explicitly with the *option(inference "urn:ontology")* syntax extension only when searching for a generic km4c:Service or when searching using a MacroClass (the classes that are direct son of Service class). You may add a new class as son of an already existing macro class or you can add both a new macro class and a new class, however currently you have to add them with the <http://www.disit.org/km4city/schema#> prefix because the apis use this prefix for the categories specified.
