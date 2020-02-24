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


