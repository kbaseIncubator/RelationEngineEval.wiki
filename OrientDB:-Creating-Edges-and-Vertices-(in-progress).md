### Starting up

connect

    (orientdb) docker exec -it orientdb /orientdb/bin/console.sh

    OrientDB console v.3.0.1 - Veloce (build d31da1499f29f04af751d0a8ad108152b2593c8b, branch develop) 
    https://www.orientdb.com
    Type 'help' to display all the supported commands.
    orientdb> sh: tput: not found
    orientdb> connect remote:localhost root root
    OK
    orientdb {server=remote:localhost}> list connections

    +----+----+----------------+------+-------------------+--------+----+-----------+--------+
    |#   |ID  |REMOTE_ADDRESS  |PROTOC|LAST_OPERATION_ON  |DATABASE|USER|COMMAND    |TOT_REQS|
    +----+----+----------------+------+-------------------+--------+----+-----------+--------+
    |0   |2   |/127.0.0.1:43434|binary|2018-06-08 10:34:32|-       |-   |Server Info|2       |
    +----+----+----------------+------+-------------------+--------+----+-----------+--------+

    orientdb {server=remote:localhost}> list databases

    Found 0 databases:

create database

    orientdb {server=remote:localhost}> create database remote:/orientdb/databases/learning root root

    Creating database [remote:/orientdb/databases/learning] using the storage type [PLOCAL]...
    Database created successfully.

    Current database is: remote:/orientdb/databases/learning
    orientdb {db=learning}> list databases

    Found 1 databases:

    * learning 

    orientdb {db=learning}> 

reconnecting to the existing database

    orientdb {db=learning}> exit

    (orientdb) docker exec -it orientdb /orientdb/bin/console.sh

    OrientDB console v.3.0.1 - Veloce (build d31da1499f29f04af751d0a8ad108152b2593c8b, branch develop) 
    https://www.orientdb.com
    Type 'help' to display all the supported commands.
    orientdb> sh: tput: not found
    orientdb> connect remote:localhost/orient/database/learning root root

    Connecting to database [remote:localhost/orient/database/learning] with user 'root'...OK
    orientdb {db=learning}> 

## [Graphical database](https://orientdb.com/docs/last/Tutorial-Working-with-graphs.html)

### Nodes (Vertices)

OrientDB comes with a vertex class, V, that can be extended.    It basically has the minimal information for a node- a name and connecting edges.   

