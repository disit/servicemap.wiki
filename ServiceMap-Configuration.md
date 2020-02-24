The servicemap configuration is split among the *servicemap.properties* file and some tables in the ServiceMap database.

## servicemap.properties
This file is located in the $TOMCAT_HOME/servicemap/servicemap.properties

|property|default value|note|
|--------|-------------|----|
|debug|false|if set to *true* debug messages are shown in the catalina.out file|
|urlMySqlDB|jdbc:mysql://localhost:3306/|jdbc url for mysql connection|
|dbMySql|ServiceMap|database used|
|userMySql|user|username used for the connection|
|passMySql|password|password used for the mysql connection|
|maxConnectionsMySql|100|maximum number of connections to the database|
|maxWaitMySql|1000|max time in milliseconds to wait for a connection|
|poolTypeMySql|grow|type of pool for the mysql connection, block=wait if exausted,fail=fail if exausted, grow=grow if exausted|
|enableIoTChecker|false| if *true* access to iot devices is limited depending on the access token provided|
|iotCheckerPassword||is a very complex hex string that should be passed as apikey parameter to avoid iot check control|
|iotCacheMaxTime|600|number of seconds a type of access of a specific serviceuri (public or private) is cached before reevaluating it|
|datamanagerEndpoint|http://localhost:8080/datamanager/api/|url to datamanager endpoint|
