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

## Install ServiceMap

    sudo apt-get install tomcat8
    sudo apt-get install java-jdk-8
    sudo apt-get install mysql

