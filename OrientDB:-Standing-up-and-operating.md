... startup instructions [here](https://orientdb.com/docs/last/)

Install (via docker)

    docker run -d --name orientdb -p 2424:2424 -p 2480:2480 -e  ORIENTDB_ROOT_PASSWORD=root orientdb:latest

    Unable to find image 'orientdb:latest' locally
    latest: Pulling from library/orientdb
    ff3a5c916c92: Pull complete 
    a8906544047d: Pull complete 
    ae9db8d675e1: Pull complete 
    2f6e3aeb46e2: Pull complete 
    52f38b1b7a52: Pull complete 
    Digest: sha256:f015ab80cedd2e781644ad76550b47b85a6bc03eed780b1ce850535de5dcb678
    Status: Downloaded newer image for orientdb:latest
    a95f71f30e1fa61fb76e6ae2137ab263d81c8fafb37c1e7e51e4472951f9d30f

Looks like it installed the image:

    docker images
    REPOSITORY                      TAG                                                                    IMAGE ID            CREATED             SIZE
    orientdb                        latest                                                                 4b1b9650f2c1        5 hours ago         143MB
                                                        
Trying to run

    docker run orientdb


Generates copious output and hangs, the Virtual box is showing ~50% CPU - maybe this is the server running and we connect clients from outside the server?

*AHA* found [this helpful page at Dockerhub](https://hub.docker.com/_/orientdb/)

    docker run --rm -it orientdb /orientdb/bin/console.sh

    OrientDB console v.3.0.1 - Veloce (build d31da1499f29f04af751d0a8ad108152b2593c8b, branch develop) 
    https://www.orientdb.com
    Type 'help' to display all the supported commands.
    orientdb> sh: tput: not found
    orientdb> help

generates the command list

    orientdb> exit

exits the docker image cleanly.

However was **NOT** able to connect to the running server.

***

Resumed trying, this time following, more-or-less, the instructions from [the Broad Institute page](https://github.com/broadinstitute/docker-orientdb), and the first thing they do is to copy out
the needed file structure from the image

    docker cp orientdb:/orientdb/config .
    docker cp orientdb:/orientdb/databases .
    docker cp orientdb:/orientdb/backup .

which will be mounted when the server container runs.  This is how we want to run OrientDB anyway, because we want the database to be permanent when the docker server container stops.

Lots of things *didn't* work, eventually had to remove the -e ORIENTDB_ROOT_PASSWORD=root override on the server command line and instead edit the host config/orientdb-server-config.xml file and replace the root password with the new password, *i.e.*

    <user resources="*" password="root" name="root"/>

then started the server with the external mount points:

    setenv ODB /Users/mccorkle/Biosciences/KBase/RelationEngine/OrientDB/orientdb

    docker run -d --name orientdb -p2424:2424 -p2480:2480 \
        -v $ODB/config:/orientdb/config \
        -v $ODB/databases:/orientdb/databases \
        -v $ODB/backup:/orientdb/backup \
        orientdb:latest

Once that was running

    docker exec -it orientdb /orientdb/bin/console.sh

    OrientDB console v.3.0.1 - Veloce (build d31da1499f29f04af751d0a8ad108152b2593c8b, branch develop) 
    https://www.orientdb.com
    Type 'help' to display all the supported commands.
    orientdb> sh: tput: not found
    orientdb> help
    orientdb> connect remote:localhost root root
    OK
    orientdb {server=remote:localhost}> list connections
    +----+----+----------------+------+-------------------+--------+----+-----------+--------+
    |#   |ID  |REMOTE_ADDRESS  |PROTOC|LAST_OPERATION_ON  |DATABASE|USER|COMMAND    |TOT_REQS|
    +----+----+----------------+------+-------------------+--------+----+-----------+--------+
    |0   |1   |/127.0.0.1:43424|binary|2018-06-07 20:51:53|-       |-   |Server Info|2       |
    +----+----+----------------+------+-------------------+--------+----+-----------+--------+

so far so good, but now

    docker run --rm -it \
        -v $ODB/config:/orientdb/config \
        -v $ODB/databases:/orientdb/databases \
        -v $ODB/backup:/orientdb/backup 
        orientdb:latest /orientdb/bin/console.sh

    orientdb> connect remote:localhost root root
    OK
    orientdb {server=remote:localhost}> list connections

    Error: com.orientechnologies.orient.core.exception.OStorageException: Cannot connect to the remote server/database 'remote:localhost/null'

    Error: com.orientechnologies.common.io.OIOException: Error on connecting to 127.0.0.1:2424/null

    Error: java.net.ConnectException: Connection refused (Connection refused)

fails - for some reason a database name is screwing up somewhere
***
