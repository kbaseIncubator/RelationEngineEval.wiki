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

exits the docker image cleanly
