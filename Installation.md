# ServiceMap installation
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

get ServiceMap from github and build it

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

edit the file servicemap.properties (if you changed the mysql password)

    # install
    sudo ./servicemap-install.sh
